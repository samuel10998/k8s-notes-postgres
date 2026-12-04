# Postup

Čo som robil krok po kroku, s príkazmi, výsledkami a problémami. Prostredie: Windows 11, PowerShell 5.1, Docker Desktop. Výstupy z terminálu som nahrával cez `Start-Transcript` do `logs/`, ktorý je v `.gitignore`.

---

## Krok 1: repo a aplikácia (`main`)

**Cieľ:** mať repo na GitHube a v ňom aplikáciu presne tak, ako ju dodali vývojári.

1. Na GitHube som vytvoril verejné repo `k8s-notes-postgres` s README a licenciou MIT.
2. Lokálne som repo inicializoval a prepojil s GitHubom:

   ```powershell
   git init
   git remote add origin https://github.com/samuel10998/k8s-notes-postgres.git
   git fetch origin
   git reset --mixed origin/main
   git branch -M main
   git branch --set-upstream-to=origin/main main
   ```

   Repo som stiahol ako zip, preto tento postup. Jednoduchšie je `git clone`, ktorý spraví všetky tieto kroky naraz.

3. Do repa som pridal priečinok `app/` bez mojich zmien.
4. Pridal som `.gitignore` s `logs/`, aby sa výstupy z `Start-Transcript` nedostali do Gitu.
5. Commit a push do `main`.

### Problém: logy v staging area

`.gitignore` som vytvoril až po prvom `git add .`, takže `logs/logs_1.txt` už bol pridaný. `.gitignore` sa týka len súborov, ktoré Git ešte nesleduje, preto ďalšie `git add .` súbor neodstránili.

Riešenie:

```powershell
git rm -rf --cached logs/
```

`-f` bolo potrebné, lebo transcript do súboru stále zapisoval a verzia v staging area sa líšila od súboru na disku. Do commitu išlo 5 súborov bez logov.

**Poučenie:** `.gitignore` vytvoriť pred prvým `git add`.

---

## Krok 2: Dockerfile (`feature/docker`)

**Cieľ:** malý image API, ktorý sa postaví vždy rovnako a nebeží ako root.

```powershell
git switch -c feature/docker
```

### Výber base image

- Go je kompilovaný jazyk. Na build treba kompilátor (image `golang`), na beh stačí hotová binárka.
- Preto multi-stage build: build stage `golang:1.27.4-alpine3.24`, výsledný image `alpine:3.24.3`.
- Go 1.27 je aktuálna podporovaná verzia. `go.mod` vyžaduje 1.24 alebo novšiu.
- Alpine som zvolil, lebo je malý a má shell, takže sa dá ísť do kontajnera (`docker exec`, neskôr `kubectl exec`). Distroless alebo scratch by boli menšie, ale bez shellu.
- Tagy sú presné (verzia Go aj Alpine), nie `latest`.

### Čo robí Dockerfile

1. Build stage: `WORKDIR /app`, skopíruje `go.mod` a `go.sum`, `go mod download`, skopíruje zvyšok kódu, `go build` so `CGO_ENABLED=0` a verziou z `ARG VERSION`.
2. Výsledný stage: vytvorí používateľa `appuser` s UID 10001, skopíruje binárku z build stage, `USER 10001`, `EXPOSE 8080`, `CMD ["/app/notes-api"]`.

### Chyby pri písaní Dockerfile

| Chyba | Čo by spôsobila |
|---|---|
| `WORKDIR app` (relatívna cesta) | pripojí sa k `/go` z golang image, výsledok `/go/app` |
| `COPY go.mod go.sum` bez cieľa | posledný argument je cieľ, `go.mod` by sa skopíroval do súboru `go.sum` |
| chýbal `go mod download` | závislosti by sa sťahovali pri každej zmene kódu |
| chýbalo kopírovanie `main.go` | `go build` by skončil chybou `no Go files` |
| príkaz `go build` bez `RUN` | `unknown instruction` |
| verzia `1.0.0` natvrdo | pre novú verziu by sa musel meniť Dockerfile, preto `ARG VERSION` |
| `./notes-api` v build stage | appka by sa spúšťala počas buildu, spustenie patrí do `CMD` |

### Build a veľkosť

```powershell
docker build --build-arg VERSION=1.0.0 -t notes-api:1.0.0 app
docker images notes-api
```

```
IMAGE             ID             DISK USAGE   CONTENT SIZE
notes-api:1.0.0   620719b4f41e       30.6MB         10.2MB
```

- `CONTENT SIZE` je skomprimovaný image (prenos pri `push`, `pull`, `kind load`)
- `DISK USAGE` je miesto na disku: skomprimované vrstvy a k nim rozbalená kópia
- `docker images golang` nevypísal nič. BuildKit si base image pri builde drží vo vlastnej cache, nie medzi bežnými image. Zobrazil by sa až po `docker pull`.

### Test 1: bez hesla k databáze

```powershell
docker run -d --name notes-nopass notes-api:1.0.0
docker ps -a --filter name=notes-nopass
docker logs notes-nopass
```

```
STATUS: Exited (1)
level=ERROR msg="chýba premenná prostredia DB_PASSWORD, končím"
```

Appka bez povinnej premennej hneď skončí s kódom 1 a v logu povie prečo. V Kubernetes by to bol `CrashLoopBackOff`.

### Test 2: s heslom, bez databázy

```powershell
docker run -d --name notes-nopass-v2 -p 8081:8080 -e DB_PASSWORD=heslo notes-api:1.0.0
curl.exe -i http://localhost:8081/healthz
curl.exe -i http://localhost:8081/readyz
curl.exe http://localhost:8081/api/info
```

```
HTTP/1.1 200 OK
{"status":"ok"}

HTTP/1.1 503 Service Unavailable
{"error":"dial tcp [::1]:5432: connect: connection refused","status":"not ready"}

{"app":"notes-api","env":"local","hostname":"030e84253822","version":"1.0.0"}
```

- `/healthz` 200: proces žije, databázu nekontroluje
- `/readyz` 503: appka použila predvolený `DB_HOST=localhost`. Vnútri kontajnera je `localhost` samotný kontajner (`[::1]` je localhost v IPv6) a databáza v ňom nebeží. V Kubernetes bude `DB_HOST` meno Service databázy.
- `/api/info`: verzia `1.0.0` z `--build-arg`, `hostname` je začiatok ID kontajnera

### Test 3: používateľ

```powershell
docker exec notes-nopass-v2 id
```

```
uid=10001(appuser) gid=10001(appuser) groups=10001(appuser)
```

### Test 4: logy

```powershell
docker logs notes-nopass-v2
```

- prvý riadok vypíše nastavenia, s ktorými appka štartuje (`db_host=localhost`, port, verzia)
- každých 5 sekúnd: `databáza zatiaľ nie je dostupná, skúsim znova o 5 s`
- požiadavky na `/api/info` sú v logu, `/healthz` a `/readyz` sa zámerne nelogujú
- `remote=172.17.0.1` je brána siete Docker, požiadavky z PC idú cez mapovanie portu

### Test 5: druhá verzia a cache

```powershell
docker build --build-arg VERSION=1.1.0 -t notes-api:1.1.0 app
```

```
CACHED [build 2/6] WORKDIR /app
CACHED [build 3/6] COPY go.mod go.sum ./
CACHED [build 4/6] RUN go mod download
CACHED [build 5/6] COPY . .
[build 6/6] RUN CGO_ENABLED=0 go build -ldflags "-X main.version=1.1.0" -o notes-api .   7.6s
```

Zmena `VERSION` nespôsobila nové sťahovanie závislostí, znova prebehol len `go build`. Celý build trval 9,5 s.

```powershell
docker run -d --name notes-nopass-v3 -p 8082:8080 -e DB_PASSWORD=heslo notes-api:1.1.0
curl.exe http://localhost:8082/api/info
curl.exe http://localhost:8081/api/info
```

```
{"app":"notes-api","env":"local","hostname":"f982eb3bf236","version":"1.1.0"}
{"app":"notes-api","env":"local","hostname":"030e84253822","version":"1.0.0"}
```

Obe verzie bežali naraz, každá vo vlastnom kontajneri a na inom porte PC.

### Upratanie

```powershell
docker stop notes-nopass-v2 notes-nopass-v3
docker rm notes-nopass notes-nopass-v2 notes-nopass-v3
```

Bežiaci kontajner sa nedá zmazať cez `docker rm`, najprv `docker stop`. `docker stop` pošle appke `SIGTERM` a appka sa korektne ukončí. Image `1.0.0` a `1.1.0` zostali pre klaster.

### Git

```powershell
git add .
git commit -m "added Multistage Dockerfile go + alpine"
git push -u origin feature/docker
```

Pri prvom pushi novej vetvy treba `-u origin <vetva>`, potom stačí `git push`. Potom pull request do `main`, merge, `git switch main` a `git pull`.

---

## Krok 3: kind klaster (`feature/cluster`)

**Cieľ:** klaster, ktorý si ktokoľvek vytvorí z repa jedným príkazom, s presnou verziou Kubernetes.

### Verzie

```powershell
winget install Kubernetes.kind
kind version
kubectl version --client
```

```
kind v0.33.0 go1.26.7 windows/amd64
Client Version: v1.34.1
```

- Klaster sa smie od kubectl líšiť najviac o 1 minor verziu (stredné číslo), preto Kubernetes 1.35.
- Node image som vybral z release notes mojej verzie kind (0.33.0) a zapísal aj s digestom: `kindest/node:v1.35.8@sha256:07b2536e...`
- Image musí byť pri každom uzle. Uzol bez neho by dostal predvolenú verziu 1.37 a kubelet na workeri by bol novší ako API server.

### Config a vytvorenie

`cluster/kind-config.yaml`: klaster `notes`, 1 control-plane a 2 workery. Nie je to objekt Kubernetes (`kind.x-k8s.io/v1alpha4`), číta ho len `kind create cluster`.

```powershell
kind create cluster --config cluster/kind-config.yaml
kubectl config current-context
kubectl get nodes
```

```
kind-notes

NAME                  STATUS   ROLES           VERSION
notes-control-plane   Ready    control-plane   v1.35.8
notes-worker          Ready    <none>          v1.35.8
notes-worker2         Ready    <none>          v1.35.8
```

Každý uzol je Docker kontajner (`docker ps`). Kind som použil namiesto Kubernetes z Docker Desktop kvôli configu v repe, presnej verzii a trom uzlom. Kind je na lokálny vývoj a CI, nie na produkciu.

### Image v klastri

Uzly majú vlastné úložisko image a nevidia `docker images` z PC. Register nemám, preto `kind load`:

```powershell
kind load docker-image notes-api:1.0.0 notes-api:1.1.0 --name notes
docker exec notes-worker crictl images | Select-String notes-api
```

```
docker.io/library/notes-api   1.0.0   fbd2c16680c99   10.2MB
docker.io/library/notes-api   1.1.0   6ef8726983a7d   10.2MB
```

Po novom builde alebo novom klastri treba `kind load` zopakovať.

### Problémy

- `kind` nebol rozpoznaný príkaz: nebol nainštalovaný. Po `winget install` treba otvoriť nový PowerShell.
- `cannot find the path specified`: príkaz som spustil z priečinka `logs`, takže relatívna cesta nesedela.
- v configu bolo dvakrát `image: image:` a `image:` bol odsadený viac ako `role:`
- v configu som mal `extraPortMappings` z prvého projektu, zatiaľ ich netreba

## Krok 4: Kubernetes manifesty a overenie (`feature/k8s`)

**Cieľ:** API a PostgreSQL bežia v klastri, konfigurácia je oddelená od image, heslo nie je v Gite a dáta databázy sú na PVC.

### Súbory

| Súbor | Obsah |
|---|---|
| `00-namespace.yaml` | Namespace `notes-dev` |
| `10-configmap.yaml` | ConfigMap `notes-config` |
| – | Secret `notes-secret`, vytváram ho príkazom |
| `20-postgres-pvc.yaml` | PVC `notes-pvc`, 1Gi |
| `21-postgres.yaml` | PostgreSQL a Service `postgres` |
| `30-api.yaml` | API (2 repliky) a Service `notes-api` |

Čísla určujú poradie pri `kubectl apply -f k8s/`. PVC je v samostatnom súbore, aby sa pri mazaní databázy nezmazali dáta.

```powershell
kubectl apply -f k8s/00-namespace.yaml
kubectl create secret generic notes-secret --from-literal=DB_PASSWORD=<heslo> -n notes-dev
kubectl apply -f k8s/
```

### Rozhodnutia

- ConfigMap: `APP_ENV=dev`, `DB_HOST=postgres` (meno Service databázy), `DB_PORT`, `DB_NAME=notes`, `DB_USER=notes`, `DB_SSLMODE=disable`. `PORT` tam nie je, je napísaný natvrdo v Deploymente aj v probách.
- Secret: heslo nie je v Gite. Base64 v Secrete nie je šifrovanie, dá sa dekódovať bez kľúča.
- PostgreSQL `16.16-trixie`: na verzii 16 vývojári appku testovali. Debian namiesto Alpine kvôli štandardnému správaniu (glibc).
- Databáza dostáva `POSTGRES_DB`, `POSTGRES_USER` a `POSTGRES_PASSWORD` cez `env` + `valueFrom` (`configMapKeyRef`, `secretKeyRef`), lebo čaká iné mená premenných. API dostáva všetko cez `envFrom`, lebo mená sedia.
- Databáza: `strategy: Recreate`, aby nikdy nebežali dve inštancie nad jedným diskom. `PGDATA` je v podpriečinku kvôli diskom s `lost+found` v cloude.
- API: readiness na `/readyz` (kontroluje databázu), liveness na `/healthz`. Liveness nesmie kontrolovať databázu, inak by pri jej výpadku reštartovala API dokola.
- Service `notes-api` počúva na 80 a posiela na 8080.

PVC bolo `Pending`, kým nenaštartovala databáza (`WaitForFirstConsumer`), potom prešlo do `Bound`.

### Overenie

```powershell
kubectl get pods -n notes-dev
kubectl logs -l app=notes-api -n notes-dev --prefix
kubectl get endpointslices -n notes-dev
```

- všetky Pody `Running` a `1/1`
- v logoch API sú hodnoty z ConfigMapy (`env=dev db_host=postgres`) a `databáza je dostupná, appka je pripravená`
- Service `notes-api` má dve IP s portom 8080, `postgres` jednu s 5432

```powershell
# druhé okno
kubectl port-forward svc/notes-api -n notes-dev 8083:80

# prvé okno
Invoke-RestMethod -Method Post -Uri http://localhost:8083/api/notes -ContentType "application/json" -Body '{"text":"prva poznamka z klastra"}'
curl.exe http://localhost:8083/api/notes
curl.exe http://localhost:8083/readyz
```

```
[{"id":1,"text":"prva poznamka z klastra","host":"notes-api-6d9c8ddf6f-7mmps",...}]
{"status":"ready"}
```

`port-forward` ide vždy na jeden Pod. Rozdelenie na obe repliky som overil zvnútra klastra:

```powershell
kubectl run test -it --rm --image=busybox:1.36 --restart=Never -n notes-dev
# vnútri, viackrát:
wget -qO- http://notes-api/api/info
```

Odpovedali obe repliky (`7mmps` aj `pvljq`). Krátke meno `notes-api` funguje vďaka `search` v `/etc/resolv.conf`.

```powershell
kubectl exec -n notes-dev deploy/postgres-deployment -- psql -U notes -d notes -c "SELECT * FROM notes;"
```

```
  1 | prva poznamka z klastra | notes-api-6d9c8ddf6f-7mmps | 2026-11-29 16:03:56+00
```

Poznámka zapísaná cez API je v databáze.

### Klaster po vypnutí PC

`kubectl` hlásil `connection refused` na `127.0.0.1:9385`. Uzly kind sa po vypnutí PC nespustili samy.

```powershell
docker ps -a --filter name=notes
docker start notes-control-plane notes-worker notes-worker2
```

Pody sa potom reštartovali (`RESTARTS 1`). API asi 30 sekúnd hlásilo `lookup postgres: i/o timeout`. Nebola to databáza, ešte nebežal DNS v klastri (CoreDNS). Appka nespadla, počkala a pripojila sa sama.

### Problémy

- `accessModes` a `ports` som zapísal ako text, majú byť zoznam
- `volumes` bol pod `spec` Deploymentu, patrí do `template.spec` vedľa `containers`
- v Deploymente chýbal `namespace`, objekt by vznikol v `default`
- `selector` v Service bol prázdny, Service by nemala endpointy
- `kind not set`: na prvom riadku súboru bola medzera pred `apiVersion`
- `configMapRef` a `secretRef` som dal pod `ports`, patria pod `envFrom`
- readiness probe nemala `port`
- často som zabudol `-n notes-dev` a kubectl hľadal v `default`
- `kubectl run test -it -rm -i busy-box`: správne je `--rm --image=busybox:1.36`
- `curl.exe` s JSON s medzerami v PowerShelli 5.1 nefunguje, preto `Invoke-RestMethod`
- `Failed to connect`: `port-forward` nebežal, alebo bol na inom porte, než na ktorý som volal

---

## Krok 5: prevádzka (`feature/operations`)

**Cieľ:** vyskúšať, ako sa appka správa pri bežných zásahoch: škálovanie, nová verzia, rollback, zmena konfigurácie, výpadok Podu a databázy.

Pody som sledoval v druhom okne (`kubectl get pods -n notes-dev -o wide -w`) a z busyboxu v klastri som v slučke volal API:

```sh
while true; do wget -qO- -T 2 http://notes-api/api/info; echo; sleep 1; done
```

### Škálovanie

```powershell
kubectl scale --replicas=3 deployment/notes-api -n notes-dev
kubectl scale --replicas=2 deployment/notes-api -n notes-dev
```

- nový Pod bol najprv `Running 0/1`, až po readiness `1/1`, a vtedy pribudol do endpointov (3 IP)
- pri návrate na 2 skončil najnovší Pod (`Completed`, appka sa korektne ukončila po `SIGTERM`)
- `scale` mení len klaster, v súbore zostáva `replicas: 2`

### Nová verzia a rollback

```powershell
kubectl set image deployment/notes-api notes-api=notes-api:1.1.0 -n notes-dev
kubectl rollout status deployment/notes-api -n notes-dev
kubectl rollout history deployment/notes-api -n notes-dev
kubectl rollout undo deployment/notes-api --to-revision=1 -n notes-dev
```

- rolling update: vznikol nový ReplicaSet (nový hash v mene Podov), chvíľu bežali 3 Pody a starý skončil až vtedy, keď bol nový Ready. Slučka prešla z `1.0.0` na `1.1.0` bez chyby.
- rollback znova použil starý ReplicaSet (pôvodný hash). Revízia 1 sa v histórii zmenila na 3.
- pri rollbacku jedna požiadavka skončila `wget: download timed out`. Pod skončil skôr, než sa zmena endpointov dostala na všetky uzly. Pomohol by `preStop` hook s krátkym čakaním.
- v praxi by som verziu menil v súbore a commitol. `set image` spôsobí, že klaster sa líši od Gitu.

### Zmena ConfigMapy

- `APP_ENV` som v súbore zmenil na `development` a aplikoval. `/api/info` stále vracal `dev`.
- premenné z `envFrom` sa načítajú len pri štarte kontajnera, preto `kubectl rollout restart deployment/notes-api -n notes-dev`. Potom `development`.
- nakoniec som vrátil `dev`

### Self-healing

```powershell
kubectl delete pod <api-pod> -n notes-dev
kubectl describe pod <novy-pod> -n notes-dev
```

- hneď vznikol nový Pod s rovnakým hashom
- nový Pod má `Controlled By: ReplicaSet/notes-api-...` a ReplicaSet má `Controlled By: Deployment/notes-api`. Deployment spravuje ReplicaSety, ReplicaSet spravuje Pody.

### Databáza

```powershell
kubectl rollout restart deployment/postgres-deployment -n notes-dev
kubectl delete pod -l app=postgres -n notes-dev
kubectl delete deployment postgres-deployment -n notes-dev
kubectl apply -f k8s/21-postgres.yaml
kubectl exec -n notes-dev deploy/postgres-deployment -- psql -U notes -d notes -c "SELECT * FROM notes;"
```

- vo všetkých troch prípadoch poznámka zostala, PVC aj volume boli rovnaké
- databáza vždy naštartovala na `notes-worker`, lebo PV z `local-path` je priečinok na tom uzle
- pri `rollout restart` sa uplatnila stratégia `Recreate`. Pri zmazaní Podu nie: nový Pod vznikol skôr, než starý skončil.
- API počas výpadku nereštartovalo (`RESTARTS 0`), liveness databázu nekontroluje. `/readyz` vrátil na 1 až 2 sekundy 503, ale readiness probe (každých 10 s, 3 neúspechy) taký krátky výpadok nezachytila, takže API zostalo `1/1`.

### Problémy

- `rollout history notes-api` bez druhu objektu nefungoval, treba `deployment/notes-api`
- `/api/readyz` vrátil 404, správna cesta je `/readyz`
- sledovanie s `-l app=notes-api` ukázalo len API, na databázu treba sledovať bez filtra
- po vrátení `APP_ENV` Git hlásil zmenu: v pôvodnom súbore bola medzera na konci riadku. Súbor som vrátil cez `git restore`.

---

## Krok 6: riešenie porúch (`feature/troubleshooting`)

**Cieľ:** zámerne pokaziť tri veci, nájsť príčinu cez kubectl a opraviť. Poruchy som robil priamo cez `kubectl`, súbory v repe som nemenil.

### 1. Zlý tag image

```powershell
kubectl set image deployment/notes-api notes-api=notes-api:test -n notes-dev
kubectl describe pod <novy-pod> -n notes-dev
kubectl rollout history deployment/notes-api -n notes-dev
kubectl rollout undo deployment/notes-api --to-revision=5 -n notes-dev
```

- príznak: nový Pod `0/1 ImagePullBackOff`, staré Pody bežali ďalej a API odpovedalo s `1.0.0`
- príčina: v eventoch `pull access denied, repository does not exist`. Tag `test` v kinde nie je, a tak sa ho kubelet pokúsil stiahnuť z Docker Hubu.
- bez výpadku: nový Pod nebol Ready, a pri `maxUnavailable: 0` rollout staré Pody nevypol, len sa zasekol
- oprava: rollback na poslednú funkčnú revíziu. `rollout restart` by nepomohol, lebo šablóna by mala stále zlý tag.
- opravu treba overiť na Deploymente, nie na starom Pode, ten sa počas poruchy vôbec nezmenil

### 2. Zlý `targetPort` v Service

```powershell
kubectl edit svc/notes-api -n notes-dev        # targetPort 8080 -> 8000
kubectl describe svc notes-api -n notes-dev
kubectl port-forward svc/notes-api -n notes-dev 8084:80
curl.exe -i localhost:8084/api/info
```

- príznak: Pody `Running 1/1`, Service má endpointy, ale API neodpovedá (`Empty reply from server`, v port-forwarde `connection refused` na 8000)
- príčina: `describe svc` ukazuje `TargetPort: 8000`, ale `describe pod` ukazuje kontajner na `8080`
- Pod bol aj tak Ready, lebo probes idú priamo na Pod, nie cez Service
- oprava: `kubectl edit svc` späť na 8080, alebo `kubectl apply -f k8s/30-api.yaml`. Service nemá revízie, `rollout undo` na ňom nefunguje.
- port-forward ide priamo do Podu, Service použije len na zistenie portu. Port-forward spustený pred poruchou preto fungoval ďalej.

### 3. Zlé heslo k databáze

```powershell
kubectl edit secret notes-secret -n notes-dev  # DB_PASSWORD na iné heslo
kubectl rollout restart deployment/notes-api -n notes-dev
kubectl describe pod <novy-pod> -n notes-dev
kubectl logs <novy-pod> -n notes-dev
```

- hodnoty v Secrete sú v base64: `[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("heslo"))`
- bez reštartu sa nič nestalo, lebo premenné z `envFrom` sa čítajú len pri štarte
- príznak: nový Pod `Running 0/1`, `RESTARTS 0`, v eventoch `Readiness probe failed: ... 503`. Staré Pody mali staré heslo a bežali ďalej.
- `RESTARTS 0`, lebo liveness (`/healthz`) databázu nekontroluje. Proces žije, len nie je pripravený.
- príčina: v logoch `pq: password authentication failed for user "notes"`
- oprava: vrátiť pôvodné heslo do Secretu a znova `rollout restart`. `rollout undo` by vrátil staré Pody, ale v Secrete by zostalo zlé heslo.
- Postgres použije `POSTGRES_PASSWORD` len pri prvej inicializácii prázdneho volume. Zmena Secretu heslo v databáze nezmení, na to treba `ALTER USER` v `psql`.

### Čo si z toho beriem

- postup: `get pods` → `describe` (eventy) → `logs` → Service a endpointy
- `rollout restart` treba vtedy, keď sa zmení niečo mimo Deploymentu, čo Pody čítajú pri štarte: ConfigMap, Secret alebo image s rovnakým tagom
- Secret si pozerám cez `kubectl get secret -o yaml`, nie cez `edit`, aby som ho omylom nezmenil

---

## Krok 7: Ingress cez Traefik (`feature/ingress`)

**Cieľ:** API dostupné na `http://notes.localhost` bez port-forwardu.

### Klaster s mapovaním portov

- do `cluster/kind-config.yaml` som control-plane uzlu pridal `extraPortMappings`: `127.0.0.1:80` → `30080` a `127.0.0.1:443` → `30443`. Vďaka `listenAddress: 127.0.0.1` je appka dostupná len z môjho PC, nie z celej siete.
- mapovanie sa do bežiaceho klastra pridať nedá, preto som klaster zmazal a vytvoril znova (`kind delete cluster --name notes`, `kind create cluster --config ...`). Appku som nasadil podľa README a tým som zároveň overil, že README funguje od nuly.
- `kind create` skončil chybou `port is already allocated`. Port 80 mal namapovaný kind klaster `aspecta` zo staršieho projektu. Zastavil som jeho kontajnery:

```powershell
docker stop $(docker ps -q --filter "label=io.x-k8s.kind.cluster=aspecta")
```

### Traefik

```powershell
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm search repo traefik/traefik --versions
helm install traefik traefik/traefik --kube-context kind-notes -n traefik --create-namespace --version 42.4.3 -f cluster/traefik-values.yaml
```

- chart `42.4.3` (Traefik v3.7.20), posledná opravná verzia pred novou major verziou 43
- `cluster/traefik-values.yaml`: Service typu `NodePort`, `web` na 30080 a `websecure` na 30443. Predvolený `LoadBalancer` by v kinde zostal s `EXTERNAL-IP <pending>`.
- NodePort musí byť z rozsahu 30000 až 32767, preto mapovanie z portu 80 na 30080
- prvý `install` som spustil bez `-f`, takže vznikol `LoadBalancer` s náhodnými portami. Opravil som to cez `helm upgrade` s `-f` (revízia 2). Values treba dávať pri každom `upgrade`.
- overenie: Service `NodePort` s `80:30080`, Pod `1/1`, IngressClass `traefik`, `http://localhost` vráti 404 od Traefiku

### Ingress

- `k8s/40-ingress.yaml`: `ingressClassName: traefik`, host `notes.localhost`, cesta `/` (`Prefix`), backend `notes-api:80`
- `describe ingress` ukázal backend s IP oboch Podov na porte 8080

### Overenie

- `curl.exe http://notes.localhost/readyz` vráti `ready`
- `/api/info` strieda `hostname` medzi oboma Podmi. Traefik rozkladá požiadavky na všetky endpointy, kým port-forward ide stále do jedného Podu.
- `http://localhost` vráti 404: Traefik smeruje podľa hlavičky `Host` a pravidlo je len pre `notes.localhost`
- `Invoke-RestMethod` na `notes.localhost` skončil `The remote name could not be resolved`. `curl.exe` a prehliadač posielajú `*.localhost` samy na `127.0.0.1`, PowerShell 5.1 sa pýta DNS vo Windowse. POST som preto poslal cez `curl.exe` s telom v súbore. Druhá možnosť je záznam v súbore `hosts`.

### Problémy

- Helm nebol nainštalovaný: `winget install Helm.Helm` a nové okno PowerShellu
- `kind delete cluster notes` bez `--name` nefunguje, `kubectl config delete-cluster` zmaže len záznam v kubeconfigu, nie klaster
- `\` na pokračovanie riadku je z bashu, v PowerShelli je to \`

---

## Krok 8: Helm chart (`feature/helm`)

**Cieľ:** jeden Helm chart pre celú appku, nasadený ako dev a prod v tom istom klastri.

### Chart

- štruktúru som si pozrel na ukážkovom charte z `helm create` v `logs/` a do repa som ho nedal
- `helm/notes-app/`: `Chart.yaml`, `values.yaml`, `values-prod.yaml` a `templates/` s manifestmi z `k8s/` okrem namespace
- `version: 0.1.0` je verzia chartu, `appVersion: "1.0.0"` je verzia appky a zároveň predvolený tag image
- namespace je v šablónach z `.Release.Namespace` a mená z mena release: `<release>-config`, `-pvc`, `-postgres`, `-api`. Všetky odkazy musia sedieť: `DB_HOST`, `configMapRef`, `configMapKeyRef`, `claimName`, backend Ingressu.
- do values išlo len to, čo sa medzi prostrediami mení alebo čo chcem nastavovať: `config.appEnv`, `postgres` (storage, image, resources), `secretName`, `api` (replicas, image, resources), `ingress` (enabled, className, host)
- použitá syntax: `.Values`, `default .Chart.AppVersion` pri tagu, `toYaml | nindent 12` pri resources, `quote` pri `APP_ENV`, `if` okolo Ingressu
- `values.yaml` sú dev hodnoty, `values-prod.yaml` obsahuje len rozdiely: 3 repliky, `prod`, `notes.localhost`, 2 Gi. Helm ich spojí.
- Secret v charte nie je, chart sa naň odkazuje menom z values

### Chyby pri šablónach

- zabudnuté staré mená (`notes-config`, `notes-pvc`) a namespace natvrdo v jednej Service
- meno portu v Service s menom release malo 18 znakov, limit je 15
- tag bez `default` by dal image `notes-api:` s prázdnym tagom (`InvalidImageName`)
- `resources` API brali hodnoty zo skupiny `postgres`
- `{{ }}` vo `values.yaml` nefunguje, values nie sú šablóna

### Overenie a nasadenie

```powershell
helm lint helm\notes-app
helm template notes helm\notes-app -n notes-dev
helm template notes helm\notes-app -f helm/notes-app/values-prod.yaml -n notes-prod
helm install notes helm\notes-app -n notes-dev --dry-run=server
helm install notes helm\notes-app -n notes-dev
helm install notes helm\notes-app -f helm/notes-app/values-prod.yaml -n notes-prod
```

- pred inštaláciou som zmazal namespace `notes-dev` s objektmi z `kubectl apply`. Mali rovnaké mená a Helm by ich neprevzal (`invalid ownership metadata`). Potom som vytvoril oba namespace a Secrety.
- kľúč v Secrete musí byť `DB_PASSWORD`. S `--from-literal=heslo=...` by Postgres skončil v `CreateContainerConfigError` a API v `CrashLoopBackOff`.
- release sa v oboch namespace volá `notes`, takže objekty majú rovnaké mená a pri každom príkaze treba `-n`
- výsledok: `notes-dev.localhost` vracia `env: dev` (1 Pod), `notes.localhost` vracia `env: prod` (3 Pody)
- API má v dev, prod aj pri `kubectl apply` rovnaký hash `6d9c8ddf6f`. Šablóna Podu je rovnaká, prostredia sa líšia len obsahom ConfigMapy.

### Upgrade a rollback

```powershell
kind load docker-image notes-api:1.1.0 --name notes
helm upgrade notes helm\notes-app -f helm/notes-app/values-prod.yaml -n notes-prod
helm history notes -n notes-prod
helm rollback notes 1 -n notes-prod
```

- s tagom `1.1.0` vo `values-prod.yaml` prebehol rolling update po jednom Pode a `/api/info` vrátil `1.1.0`
- `rollback` vrátil `1.0.0` a vznikla nová revízia, ako pri `rollout undo`
- rollback nemení súbory: vo `values-prod.yaml` zostal `1.1.0` a klaster bežal na `1.0.0`, čiže drift. Tag som zo súboru zmazal.
- `APP VERSION` v `helm history` je z `Chart.yaml`, nie z tagu. Pri novej verzii appky treba zvýšiť `appVersion`.
- `upgrade` bez `-f` by použil dev hodnoty z `values.yaml`

### Checksum ConfigMapy

- do šablóny Podu API som pridal anotáciu `checksum/config` s hashom vyrenderovanej ConfigMapy
- po zmene `appEnv` a `helm upgrade` sa Pod API vymenil sám, bez `rollout restart`
- do Postgresu som ju nedal, ConfigMapu používa len pri prvej inicializácii

### Uninstall a dáta

- `helm uninstall` zmazal všetko, čo vytvoril Helm, aj PVC s dátami. Zostal Secret a namespace, tie som vytvoril cez `kubectl`.
- s anotáciou `helm.sh/resource-policy: keep` na PVC zostal disk aj po uninstalle. Nový `install` si ho prevzal a poznámky prežili.
- kým Pody po inštalácii neboli Ready, Traefik vracal `no available server`

### Problémy

- `kind load notes-api:1.1.0 -n notes-prod`: chýbal `docker-image` a image sa nahráva do klastra (`--name notes`), nie do namespace
- `helm upgrade` bez chartu skončí chybou, že čaká 2 argumenty
- po reštarte PC vracal Traefik 404 a 503, kým Pody neboli Ready

---

## Krok 9: ServiceAccount a RBAC (`feature/security`)

**Cieľ:** Pody appky bez zbytočného tokenu do API Kubernetesu a účet, ktorý smie len čítať.

### Pôvodný stav

- Pody bežali pod ServiceAccountom `default` a v `Mounts` mali token v `/var/run/secrets/kubernetes.io/serviceaccount`
- `kubectl auth can-i --list -n notes-dev --as=system:serviceaccount:notes-dev:default` ukázal len `self...reviews` a discovery URL (`/api`, `/version`...), žiadne zdroje
- appka API Kubernetesu nepoužíva, takže token v Pode len zbytočne zvyšuje riziko. Keby niekto pridelil Role účtu `default`, dostal by ju každý Pod v namespace.

### ServiceAccount pre appku

- `templates/serviceaccount.yaml`: ServiceAccount `<release>-app` s `automountServiceAccountToken: false`. Pole je na najvyššej úrovni, ServiceAccount nemá `spec`.
- API aj Postgres majú `serviceAccountName` v `spec` šablóny Podu. Patrí do `spec` Podu, nie Deploymentu.
- po `helm upgrade`: `Service Account: notes-app`, `Mounts: <none>` a appka je normálne Ready

### Viewer

- `templates/rbac.yaml`: ServiceAccount, Role a RoleBinding, všetky s menom `<release>-viewer`
- Role povoľuje `get`, `list`, `watch` na `pods` a `pods/log` (apiGroup `""`, teda základná skupina) a na `deployments` (apiGroup `apps`)
- `pods/log` je samostatný zdroj. Bez neho by `kubectl logs` neprešiel.
- v `subjects` má ServiceAccount `namespace`, User má `apiGroup` a namespace nemá. `roleRef` sa po vytvorení nedá zmeniť.

```powershell
kubectl auth can-i get pods -n notes-dev --as=system:serviceaccount:notes-dev:notes-viewer      # yes
kubectl auth can-i delete pods -n notes-dev --as=system:serviceaccount:notes-dev:notes-viewer   # no
kubectl auth can-i get secrets -n notes-dev --as=system:serviceaccount:notes-dev:notes-viewer   # no
kubectl auth can-i get pods -n notes-prod --as=system:serviceaccount:notes-dev:notes-viewer     # no
```

- `get pods` a `logs` s `--as` fungovali, `get secrets` skončil `Forbidden` s údajmi, kto, aké sloveso, aký zdroj a v ktorom namespace
- Role platí len vo svojom namespace. Do `notes-prod` sa viewer z `notes-dev` nedostane, prod má vlastného viewera.

### Problémy

- `can-i --list` bez `--as` ukázal moje oprávnenia (admin kindu, `*.*`), nie ServiceAccountu
- v prvej verzii RoleBindingu boli `subjects` typu `User` zo zoznamu `rbac.viewers`, ktorý vo values nebol. Helm by skončil chybou `nil pointer` a ServiceAccount `notes-viewer` by nemal žiadne práva.
- RoleBindingu chýbal `namespace`. Helm by ho pri inštalácii doplnil, ale v ostatných šablónach ho mám.

---

## Krok 10: NetworkPolicy a securityContext (`feature/hardening`)

**Cieľ:** k Podom sa dostane len to, čo musí, a kontajnery bežia s čo najmenšími právami.

### NetworkPolicy

Pred zmenou sa k dev databáze dostal ktokoľvek v klastri, aj Pod z `notes-prod`:

```powershell
kubectl run pgtest --rm -it --restart=Never --image=postgres:16.16-trixie -n notes-dev -- pg_isready -h notes-postgres -p 5432 -t 5
kubectl run pgtest --rm -it --restart=Never --image=postgres:16.16-trixie -n notes-prod -- pg_isready -h notes-postgres.notes-dev -p 5432 -t 5
```

Obe odpovedali `accepting connections`.

`templates/networkpolicy.yaml` obsahuje tri politiky:

| Politika | Na koho (`podSelector`) | Kto smie dnu |
|---|---|---|
| `<release>-default-deny` | všetky Pody (`{}`) | nikto |
| `<release>-allow-api-to-postgres` | Postgres | Pody API, TCP 5432 |
| `<release>-allow-traefik-to-api` | API | namespace `traefik` (`kubernetes.io/metadata.name`), TCP 8080 |

Najprv som nasadil len default deny, aby som videl, čo sa zablokuje:
- `notes-dev.localhost` vrátil po 30 sekundách **504 Gateway Timeout**. Politika pakety zahodí, Traefik nedostane odpoveď a čaká.
- `pgtest` skončil v stave `Error` s `no response`
- starý Pod API zostal Ready, lebo spojenie s databázou vzniklo pred politikou a readiness ho každých 10 sekúnd udržiavala. Nový Pod API sa už nepripojil a zostal `0/1`.
- probes z kubeletu politika neblokuje

Po pridaní dvoch povoľujúcich politík sa nový Pod API sám pripojil, `notes-dev.localhost` fungoval a `pgtest` z dev aj prod dostal `no response`.

Na čo si dať pozor:
- v politike je port **kontajnera** (8080), nie Service (80)
- `podSelector` a `namespaceSelector` v jednej položke `from` znamenajú „a zároveň“, v dvoch položkách „alebo“

Chyby, ktoré Traefik vracia pri probléme za ním:

| Kód | Význam |
|---|---|
| 502 Bad Gateway | spojenie s Podom odmietnuté, napríklad zlý port |
| 503 no available server | Service nemá žiadny Ready Pod |
| 504 Gateway Timeout | Pod neodpovedal včas, často sieťové blokovanie |

### securityContext

**API:**
- Pod: `runAsNonRoot: true`, `runAsUser` a `runAsGroup` 10001 (ako v Dockerfile), `seccompProfile: RuntimeDefault`
- kontajner: `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `capabilities.drop: ["ALL"]`
- `kubectl exec deploy/notes-api -n notes-dev -- id` vrátil `uid=10001(appuser)`, `touch /app/test` skončil `Read-only file system` a appka fungovala ďalej

**Postgres:**
- rovnaké nastavenia s používateľom a skupinou 999 (`postgres` v oficiálnom image)
- Pod skončil v `CrashLoopBackOff`. `logs --previous` vrátil `unable to retrieve container logs`, lebo pri rýchlych reštartoch bola predchádzajúca inštancia už upratatá. `describe` ukázal `Exit Code: 1` a v logoch aktuálnej inštancie bolo:
  `FATAL: could not create lock file "/var/run/postgresql/.s.PGSQL.5432.lock": Read-only file system`
- oprava: dva `emptyDir` volume pripojené na `/var/run/postgresql` a `/tmp`
- potom Postgres naštartoval a poznámky na PVC zostali. Hláška entrypointu o `chmod` je neškodná.

### Problémy

- `emptyDir` v `volumes` bez `volumeMounts` nestačí, kontajner ho nevidí
- tabulátor za hodnotou v YAML-e, radšej nikdy

---

## Krok 11: Argo CD (`feature/argocd`)

**Cieľ:** appku nenasadzovať ručne cez `helm upgrade`, ale cez Git. Argo CD v klastri sleduje vetvu `main` a udržiava klaster podľa nej.

### Inštalácia

```powershell
helm search repo argo/argo-cd --versions
helm show values argo/argo-cd --version 10.20.4 | Out-File -Encoding utf8 logs/argocd-default-values.yaml
helm install argocd argo/argo-cd --version 10.20.4 -n argocd --create-namespace -f cluster/argocd-values.yaml
```

- chart `10.20.4` (Argo CD v3.6.4), najnovšia opravná verzia riady 10.x, nie čerstvá major verzia
- `cluster/argocd-values.yaml`: `global.domain: argocd.localhost`, `configs.params."server.insecure": true` (HTTP, TLS by riešil Ingress) a `server.ingress` s triedou `traefik`
- 7 Podov: application-controller (porovnáva Git s klastrom, StatefulSet), repo-server (renderuje chart), server (API a UI), applicationset-controller, dex, notifications a redis
- nové CRD: `applications`, `applicationsets` a `appprojects` (`argoproj.io`). CRD a controller spolu tvoria operátor.
- heslo `admin` je v Secrete `argocd-initial-admin-secret`. `base64 -d` z návodu v PowerShelli nie je, dekódoval som ho cez `[Convert]::FromBase64String`. Heslo som zmenil (8 až 32 znakov) a Secret zmazal.

### Odovzdanie appky Argu

- na PVC som pridal `argocd.argoproj.io/sync-options: Prune=false`, aby ho Argo nezmazalo ani pri omylom zmazanej šablóne. Mergol som to do `main` skôr, ako som Argo zapol, lebo Argo číta `main`.
- `helm uninstall notes` v oboch namespace: PVC (vďaka `keep`), Secrety aj namespace zostali
- `argocd/notes-dev.yaml` a `argocd/notes-prod.yaml`: `Application` v namespace `argocd`, `source` (repo, `main`, `helm/notes-app`), `destination` (`https://kubernetes.default.svc` a namespace appky) a `syncPolicy.automated` s `prune` a `selfHeal`
- `helm.releaseName: notes`, inak by Argo použilo meno `Application` a všetky objekty by sa premenovali, aj PVC
- `valueFiles` je zoznam a cesta je relatívna k `path`, teda len `values-prod.yaml`
- `kubectl apply -f argocd/` je jediný ručný krok, ďalej nasadzuje Argo

### Ingress zostal Progressing

- obe appky boli `Synced`, ale `Progressing`. V UI bol žltý len Ingress.
- Argo považuje Ingress za zdravý, až keď má v stave adresu. Traefik je za NodePort Service, ktorá žiadnu nemá, preto bol `ADDRESS` prázdny.
- oprava v `cluster/traefik-values.yaml`: `providers.kubernetesIngress.publishedService.enabled: false` a `ingressEndpoint.ip: "127.0.0.1"`, potom `helm upgrade traefik`
- všetky Ingressy dostali `ADDRESS 127.0.0.1` a appky prešli na `Healthy`
- Argo si prevzalo pôvodné PVC (vek 2 dni) a dev poznámky prežili

### GitOps v praxi

- **zmena cez Git:** `values-prod.yaml` 3 → 2 repliky, PR, merge, Refresh. Argo do pár sekúnd jeden Pod API zmazalo. `notes-dev` sa nesynchronizoval, jeho manifest sa nezmenil.
- **selfHeal:** `kubectl scale deployment notes-api -n notes-prod --replicas=5`. Nové Pody Argo zmazalo do sekundy, ešte v stave `ContainerCreating`.
- **rollback:** `git revert --no-edit eb67547`, PR, merge. Argo vrátilo 3 repliky a v histórii zostala zmena aj jej vrátenie.

### Problémy

- commit som spravil na `main` namiesto vetvy. Push zlyhal, takže bol len lokálne. Opravil som to cez `git branch feature/argocd`, `git reset --hard origin/main` a `git switch feature/argocd`.
- `helm install argocd argo/argocd`: zlé meno chartu, chýbalo `--create-namespace` aj `-f`
- `valueFiles` ako reťazec namiesto zoznamu
- transcript do `.logs/` namiesto `./logs/`. `.logs` nie je v `.gitignore` a log by sa dostal do repa.

---

## Krok 12: GitHub Actions a vydanie z GHCR (`feature/ci`, `feature/release-1.1.0`)

**Cieľ:** image nebuildiť ručne na PC, ale v CI z kódu v Gite, pushnúť ho do registry GHCR a nasadiť cez Argo CD bez `kind load`.

### Workflow `.github/workflows/build.yaml`

| Časť | Nastavenie |
|---|---|
| `on` | `pull_request` pri zmene v `app/**` alebo vo workflow (len build), `push` tagov `v*` (build a push) |
| `permissions` | `contents: read`, `packages: write` |
| `env` | `IMAGE: ghcr.io/samuel10998/notes-api` (malými písmenami) |
| job `build` | `runs-on: ubuntu-latest`, 5 krokov |

Kroky:
1. `actions/checkout`: runner je na začiatku prázdny
2. zistenie verzie v bashi: pri tagu `${GITHUB_REF_NAME#v}` (z `v1.1.0` je `1.1.0`), pri PR `sha-${GITHUB_SHA::7}`. Výsledok ide cez `$GITHUB_OUTPUT` do `steps.version.outputs.version`.
3. `docker/login-action` do `ghcr.io` s `GITHUB_TOKEN`, len pri tagu (`if: github.ref_type == 'tag'`)
4. `docker build` s `--build-arg VERSION` a tagom `$IMAGE:<verzia>`
5. `docker push`, len pri tagu

- `${{ }}` dosadí GitHub pred spustením kroku, `$PREMENNA` bash počas behu. V logu je preto `$IMAGE` nevyhodnotené a verzia už dosadená.
- heslo nie je v súbore. `GITHUB_TOKEN` vytvorí GitHub pri každom behu a čo smie, určujú `permissions`.

### PR a vydanie

- v PR prebehli checkout, verzia a build. Login a push boli `skipped`. PR dostal zelenú fajku a až potom som ho mergol.
- pri PR je `GITHUB_SHA` skúšobný merge PR do `main`, nie commit vetvy, preto mal image tag `sha-1999334` a nie `630f4b1`
- vydanie: `git tag v1.1.0` na aktuálnom `main` a `git push origin v1.1.0` (obyčajný push tagy neposiela). Workflow prebehol so všetkými krokmi a pushol `ghcr.io/samuel10998/notes-api:1.1.0`.
- balík `notes-api` je prepojený s repom (`org.opencontainers.image.source`) a je verejný. `docker pull` bez prihlásenia prešiel.

### Nasadenie z GHCR

- vetva `feature/release-1.1.0`: `values.yaml` `api.image.repository: ghcr.io/samuel10998/notes-api`, `Chart.yaml` `appVersion: "1.1.0"` a `version: 0.2.0`
- `helm template` ukázal `image: "ghcr.io/samuel10998/notes-api:1.1.0"`
- PR, merge a Argo nasadil dev aj prod. `values-prod.yaml` image neprepisuje, takže nová verzia išla do oboch naraz.
- v `describe` Podu: `Pulling image "ghcr.io/..."` a `Successfully pulled ... in 2.47s`. `Image ID` má rovnaký digest `sha256:dcb1de79...` ako push v CI a `docker pull`.
- `/api/info` na `notes-dev.localhost` aj `notes.localhost` vracia `1.1.0`

### Problémy a poznámky

- `docker push` nepozná `-t` ani kontext, berie len meno image. Bez `if` by push bežal aj pri PR bez prihlásenia.
- upozornenie: `actions/checkout@v4` a `docker/login-action@v3` bežia na Node.js 20, ktorý GitHub vyraďuje. Treba ich zvýšiť na novšie major verzie.
- PR, ktorý mení len chart, workflow nespustí, lebo nemení `app/` ani workflow
