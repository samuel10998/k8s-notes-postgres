# k8s-notes-postgres

REST API na poznámky (Go) s databázou PostgreSQL, nasadené do lokálneho kind klastra. Je to cvičné take-home zadanie na pozíciu junior DevOps.

Kód appky v `app/` dodali vývojári. Moja časť je Dockerfile, klaster, Kubernetes manifesty, Helm chart, CI v GitHub Actions, nasadzovanie cez Argo CD a dokumentácia. Ako som postupoval a na aké problémy som narazil, je v [docs/postup.md](docs/postup.md).

## Štruktúra

```
.github/workflows/  CI: build image a push do GHCR
app/                kód appky a Dockerfile
cluster/            kind config, values pre Traefik a Argo CD
k8s/                Kubernetes manifesty (nasadenie bez Helmu)
helm/notes-app/     Helm chart (dev a prod)
argocd/             Argo CD Applications (dev a prod)
docs/               postup
```

## Požiadavky

- Windows 11, PowerShell 5.1
- Docker Desktop
- kind 0.33.0
- kubectl 1.34
- Helm
- Git
- voľné porty 80 a 443 na `127.0.0.1` (iný kind klaster s rovnakým mapovaním treba zastaviť)

## Spustenie

```powershell
# klaster (image si stiahne sám z ghcr.io/samuel10998/notes-api)
kind create cluster --config cluster/kind-config.yaml

# Traefik (ingress controller)
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik -n traefik --create-namespace --version 42.4.3 -f cluster/traefik-values.yaml

# Argo CD
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd -n argocd --create-namespace --version 10.20.4 -f cluster/argocd-values.yaml

# namespace a heslo k databáze (Secret nie je v charte ani v Gite)
kubectl create namespace notes-dev
kubectl create namespace notes-prod
kubectl create secret generic notes-secret --from-literal=DB_PASSWORD=<heslo-dev> -n notes-dev
kubectl create secret generic notes-secret --from-literal=DB_PASSWORD=<heslo-prod> -n notes-prod

# appky: odteraz ich nasadzuje Argo CD z vetvy main
kubectl apply -f argocd/
kubectl get applications -n argocd
```

Obe appky majú byť po chvíli `Synced` a `Healthy`.

Argo CD UI je na `http://argocd.localhost`, používateľ `admin`. Počiatočné heslo:

```powershell
$p = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($p))
```

Po prihlásení heslo zmeň (User Info → Update Password, 8 až 32 znakov) a počiatočný Secret zmaž: `kubectl delete secret argocd-initial-admin-secret -n argocd`.

Nasadenie bez Argo CD: chart cez `helm install notes helm\notes-app -n notes-dev` (prod s `-f helm/notes-app/values-prod.yaml`), alebo obyčajné manifesty z časti 1 cez `kubectl apply -f k8s/`. V jednom namespace sa spôsoby nedajú kombinovať, objekty majú rovnaké mená.

## Test

| Prostredie | Adresa | API Pody | `env` v `/api/info` |
|---|---|---|---|
| dev | `http://notes-dev.localhost` | 1 | `dev` |
| prod | `http://notes.localhost` | 3 | `prod` |

```powershell
curl.exe http://notes-dev.localhost/readyz
curl.exe http://notes-dev.localhost/api/info

# POST: telo v súbore, lebo PowerShell 5.1 kazí JSON s medzerami v argumentoch
Set-Content -Path logs/note.json -Value '{"text":"prva poznamka"}' -Encoding ascii
curl.exe -X POST http://notes-dev.localhost/api/notes -H "Content-Type: application/json" --data "@logs/note.json"

curl.exe http://notes-dev.localhost/api/notes
```

Pre prod rovnako s `notes.localhost`. Funguje to aj v prehliadači.

`Invoke-RestMethod` mená `*.localhost` nepozná (`The remote name could not be resolved`). `curl.exe` a prehliadač ich samy pošlú na `127.0.0.1`, PowerShell sa pýta DNS vo Windowse. Ak ho chceš použiť, pridaj do `C:\Windows\System32\drivers\etc\hosts` riadky `127.0.0.1 notes.localhost` a `127.0.0.1 notes-dev.localhost` (ako správca).

## Helm chart

- `values.yaml` sú hodnoty pre dev, `values-prod.yaml` prepisuje len to, čím sa prod líši (3 repliky, `APP_ENV=prod`, host `notes.localhost`, PVC 2 Gi)
- release sa v oboch prostrediach volá `notes`, objekty majú rovnaké mená a líšia sa namespacom. Pri každom príkaze treba `-n`.
- verzia image je `appVersion` z `Chart.yaml`, tag vo values je prázdny
- Pod API má anotáciu s hashom ConfigMapy, takže sa po zmene konfigurácie reštartuje sám
- PVC má `helm.sh/resource-policy: keep` a `argocd.argoproj.io/sync-options: Prune=false`, takže ho nezmaže ani `helm uninstall`, ani Argo CD
- Pody bežia pod ServiceAccountom `notes-app` bez tokenu a chart vytvára aj účet `notes-viewer` len na čítanie (viac v sekcii Bezpečnosť)

Kontrola chartu pred PR:

```powershell
helm lint helm\notes-app
helm template notes helm\notes-app -f helm/notes-app/values-prod.yaml -n notes-prod
```

## CI (GitHub Actions)

Workflow `.github/workflows/build.yaml`:

| Udalosť | Čo spraví |
|---|---|
| PR so zmenou v `app/` alebo vo workflow | build image (bez pushu), výsledok je kontrola v PR |
| push tagu `v*`, napríklad `v1.2.0` | build a push `ghcr.io/samuel10998/notes-api:1.2.0` |

Do GHCR sa prihlasuje automatickým `GITHUB_TOKEN` (`permissions: packages: write`), v repe nie je žiadne heslo. Balík je verejný, takže si ho klaster stiahne bez prihlásenia.

**Vydanie novej verzie:**

```powershell
# 1. CI: tag na aktuálnom main
git switch main
git pull
git tag v1.2.0
git push origin v1.2.0
```

2. počkať na zelený beh v záložke Actions
3. vo vetve zvýšiť `appVersion` (a `version`) v `helm/notes-app/Chart.yaml`, PR, merge
4. Argo CD nasadí novú verziu do dev aj prod

Lokálny build na vývoj: `docker build --build-arg VERSION=dev -t notes-api:dev app`.

## Nasadzovanie (Argo CD)

Argo CD sleduje vetvu `main`, cestu `helm/notes-app` a nasadzuje dva `Application` z `argocd/`:

| Application | Namespace | Values |
|---|---|---|
| `notes-dev` | `notes-dev` | `values.yaml` |
| `notes-prod` | `notes-prod` | `values-prod.yaml` |

- obe majú `releaseName: notes`, aby sa mená objektov nezmenili
- automatická synchronizácia s `prune` a `selfHeal`

Ako sa mení nasadenie:
- **zmena:** úprava chartu alebo values, PR, merge do `main`. Argo ju nasadí do 3 minút, hneď po kliknutí na Refresh v UI.
- **rollback:** `git revert` zlého commitu, PR, merge
- **ručné zmeny v klastri** (`kubectl scale`, `edit`) Argo do pár sekúnd vráti podľa Gitu
- `helm upgrade` ani `kubectl apply` na appku už nepoužívať, vznikol by druhý vlastník objektov

```powershell
kubectl get applications -n argocd
```

## Bezpečnosť

- **ServiceAccount `notes-app`** pre API aj Postgres s `automountServiceAccountToken: false`. Appka API Kubernetesu nepoužíva, takže v Podoch nie je žiadny token.
- **`notes-viewer`** (ServiceAccount, Role a RoleBinding) smie vo svojom namespace len čítať Pody, ich logy a Deploymenty. Secrety nevidí, nič nezmaže a do druhého prostredia sa nedostane.
- **NetworkPolicy:** v namespace je všetok prichádzajúci prenos zakázaný. K Postgresu sa dostane len API (5432), k API len Traefik (8080). Iné Pody, ani z druhého prostredia, sa k databáze nedostanú.
- **securityContext:** API beží ako UID 10001, Postgres ako 999, oba bez root práv, s read-only súborovým systémom, bez Linux capabilities a so seccomp profilom `RuntimeDefault`. Postgres má na zápis len PVC a dva `emptyDir` (`/var/run/postgresql`, `/tmp`).

```powershell
kubectl auth can-i get pods -n notes-dev --as=system:serviceaccount:notes-dev:notes-viewer      # yes
kubectl auth can-i delete pods -n notes-dev --as=system:serviceaccount:notes-dev:notes-viewer   # no
kubectl auth can-i get secrets -n notes-dev --as=system:serviceaccount:notes-dev:notes-viewer   # no
kubectl logs deploy/notes-api -n notes-dev --as=system:serviceaccount:notes-dev:notes-viewer

# databáza z iného Podu: má vrátiť "no response"
kubectl run pgtest --rm -it --restart=Never --image=postgres:16.16-trixie -n notes-dev -- pg_isready -h notes-postgres -p 5432 -t 5

# kontajner API: uid=10001 a zápis zakázaný
kubectl exec deploy/notes-api -n notes-dev -- id
kubectl exec deploy/notes-api -n notes-dev -- touch /app/test
```

## Čo je v klastri

- **API:** image `ghcr.io/samuel10998/notes-api:1.1.0` z GitHub Actions (multi-stage, 10 MB, beží ako non-root), nastavenia z ConfigMapy a heslo zo Secretu, readiness `/readyz`, liveness `/healthz`. Dev 1 replika, prod 3.
- **PostgreSQL:** `postgres:16.16-trixie`, 1 replika, dáta na PVC (dev 1 Gi, prod 2 Gi)
- **Ingress:** Traefik v3.7.20 (Helm chart 42.4.3) ako NodePort 30080/30443, kind ho mapuje na `127.0.0.1:80` a `443`. Do stavu Ingressov zapisuje adresu `127.0.0.1`, inak by ich Argo CD považovalo za `Progressing`.
- **Argo CD:** v3.6.4 (Helm chart 10.20.4) v namespace `argocd`, UI cez Traefik na `argocd.localhost`
- **klaster:** kind, 1 control-plane a 2 workery, Kubernetes 1.35.8

## Prevádzka

Overené v klastri (na nasadení z `k8s/`):
- škálovanie a update na novú verziu bez výpadku, rollback na predchádzajúcu (`kubectl scale`, `set image`, `rollout undo`)
- zmena ConfigMapy sa bez checksum anotácie prejaví až po `kubectl rollout restart`
- zmazaný Pod hneď nahradí ReplicaSet
- dáta prežijú reštart aj zmazanie Deploymentu databázy, lebo PVC je v samostatnom súbore

Podrobnosti sú v [docs/postup.md](docs/postup.md).

## Riešenie porúch

Vyskúšané tri poruchy:
- **zlý tag image:** nový Pod v `ImagePullBackOff`, staré bežia ďalej. Oprava: `rollout undo`.
- **zlý `targetPort` v Service:** Pody sú `Ready`, ale API cez Service neodpovedá. Oprava: správny port v Service.
- **zlé heslo k databáze:** nový Pod `0/1`, readiness vracia 503, chyba je v logoch. Oprava: správne heslo v Secrete a `rollout restart`.

Traefik vracia `no available server` (503), keď Service nemá žiadny Ready Pod, napríklad hneď po štarte klastra alebo inštalácii. `504 Gateway Timeout` znamená, že Pod neodpovedal, napríklad keď prenos blokuje NetworkPolicy.

Postup je v [docs/postup.md](docs/postup.md).

## Upratanie

```powershell
kubectl delete -f argocd/
kubectl delete namespace notes-dev notes-prod
helm uninstall argocd -n argocd
kind delete cluster --name notes
```

Zmazanie `Application` objekty appky v klastri nechá, zmažú sa až so zmazaním namespace (aj PVC s dátami a Secret). Zmazanie klastra odstráni všetko vrátane Traefiku a Argo CD.

Ak po vypnutí PC `kubectl` hlási `connection refused`, uzly klastra nebežia: `docker start notes-control-plane notes-worker notes-worker2`.

## Použitie AI

Kód appky vygenerovala AI (Claude) ako súčasť zadania. Pri DevOps časti som ju používal ako mentora na vysvetlenia a kontrolu, pri niektorých súboroch na opravu a na sformulovanie dokumentácie z mojich poznámok. Príkazy som spúšťal a overoval sám.

## Ďalej

- zvýšiť verzie akcií v workflow (`actions/checkout`, `docker/login-action`), staré bežia na Node.js 20
- testy v CI: `go vet` a `go test` pre appku, `helm lint` pre chart
- nová verzia najprv len do dev a do prod až po overení
- CI by po vydaní samo otvorilo PR so zmenou `appVersion`
- Traefik a Argo CD tiež pod Argo CD (app of apps)
