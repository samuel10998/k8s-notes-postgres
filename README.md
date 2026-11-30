# k8s-notes-postgres

REST API na poznámky (Go) s databázou PostgreSQL, nasadené do lokálneho kind klastra. Je to cvičné take-home zadanie na pozíciu junior DevOps.

Kód appky v `app/` dodali vývojári. Moja časť je Dockerfile, klaster, Kubernetes manifesty a dokumentácia. Ako som postupoval a na aké problémy som narazil, je v [docs/postup.md](docs/postup.md).

## Štruktúra

```
app/       kód appky a Dockerfile
cluster/   kind config a values pre Traefik
k8s/       Kubernetes manifesty
docs/      postup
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
# image
docker build --build-arg VERSION=1.0.0 -t notes-api:1.0.0 app

# klaster a image v ňom
kind create cluster --config cluster/kind-config.yaml
kind load docker-image notes-api:1.0.0 --name notes

# Traefik (ingress controller)
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik -n traefik --create-namespace --version 42.4.3 -f cluster/traefik-values.yaml

# nasadenie
kubectl apply -f k8s/00-namespace.yaml
kubectl create secret generic notes-secret --from-literal=DB_PASSWORD=<heslo> -n notes-dev
kubectl apply -f k8s/
kubectl get pods -n notes-dev
```

Všetky Pody majú byť `Running` a `1/1`.

## Test

API je cez Ingress na `http://notes.localhost`.

```powershell
curl.exe http://notes.localhost/readyz

# POST: telo v súbore, lebo PowerShell 5.1 kazí JSON s medzerami v argumentoch
Set-Content -Path logs/note.json -Value '{"text":"prva poznamka"}' -Encoding ascii
curl.exe -X POST http://notes.localhost/api/notes -H "Content-Type: application/json" --data "@logs/note.json"

curl.exe http://notes.localhost/api/notes
```

`/readyz` má vrátiť `{"status":"ready"}` a v zozname má byť uložená poznámka. Funguje to aj v prehliadači.

`Invoke-RestMethod` meno `notes.localhost` nepozná (`The remote name could not be resolved`). `curl.exe` a prehliadač ho samy pošlú na `127.0.0.1`, PowerShell sa pýta DNS vo Windowse. Ak ho chceš použiť, pridaj do `C:\Windows\System32\drivers\etc\hosts` riadok `127.0.0.1 notes.localhost` (ako správca).

## Čo je v klastri

- **API:** 2 repliky, image `notes-api:1.0.0` (multi-stage, 10 MB, beží ako non-root), nastavenia z ConfigMapy a heslo zo Secretu, readiness `/readyz`, liveness `/healthz`
- **PostgreSQL:** `postgres:16.16-trixie`, 1 replika, dáta na PVC 1 Gi
- **Ingress:** Traefik v3.7.20 (Helm chart 42.4.3) ako NodePort 30080/30443, kind ho mapuje na `127.0.0.1:80` a `443`. Pravidlo `notes.localhost` → Service `notes-api`.
- **klaster:** kind, 1 control-plane a 2 workery, Kubernetes 1.35.8

## Prevádzka

Overené v klastri:
- škálovanie a update na novú verziu bez výpadku, rollback na predchádzajúcu (`kubectl scale`, `set image`, `rollout undo`)
- zmena ConfigMapy sa prejaví až po `kubectl rollout restart`
- zmazaný Pod hneď nahradí ReplicaSet
- dáta prežijú reštart aj zmazanie Deploymentu databázy, lebo PVC je v samostatnom súbore

Podrobnosti sú v [docs/postup.md](docs/postup.md).

## Riešenie porúch

Vyskúšané tri poruchy:
- **zlý tag image:** nový Pod v `ImagePullBackOff`, staré bežia ďalej. Oprava: `rollout undo`.
- **zlý `targetPort` v Service:** Pody sú `Ready`, ale API cez Service neodpovedá. Oprava: správny port v Service.
- **zlé heslo k databáze:** nový Pod `0/1`, readiness vracia 503, chyba je v logoch. Oprava: správne heslo v Secrete a `rollout restart`.

Postup je v [docs/postup.md](docs/postup.md).

## Upratanie

```powershell
kubectl delete namespace notes-dev
kind delete cluster --name notes
```

Zmazaním namespace sa zmažú aj dáta databázy. Zmazanie klastra odstráni všetko vrátane Traefiku.

Ak po vypnutí PC `kubectl` hlási `connection refused`, uzly klastra nebežia: `docker start notes-control-plane notes-worker notes-worker2`.

## Použitie AI

Kód appky vygenerovala AI (Claude) ako súčasť zadania. Pri DevOps časti som ju používal ako mentora na vysvetlenia a kontrolu, pri niektorých súboroch na opravu a na sformulovanie dokumentácie z mojich poznámok. Príkazy som spúšťal a overoval sám.

## Ďalej

- Helm chart pre appku (dev a prod values), bezpečnosť, CI/CD
