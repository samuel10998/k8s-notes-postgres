# k8s-notes-postgres

REST API na poznámky (Go) s databázou PostgreSQL, nasadené do lokálneho kind klastra. Je to cvičné take-home zadanie na pozíciu junior DevOps.

Kód appky v `app/` dodali vývojári. Moja časť je Dockerfile, klaster, Kubernetes manifesty a dokumentácia. Ako som postupoval a na aké problémy som narazil, je v [docs/postup.md](docs/postup.md).

## Štruktúra

```
app/       kód appky a Dockerfile
cluster/   kind config
k8s/       Kubernetes manifesty
docs/      postup
```

## Požiadavky

- Windows 11, PowerShell 5.1
- Docker Desktop
- kind 0.33.0
- kubectl 1.34
- Git

## Spustenie

```powershell
# image
docker build --build-arg VERSION=1.0.0 -t notes-api:1.0.0 app

# klaster a image v ňom
kind create cluster --config cluster/kind-config.yaml
kind load docker-image notes-api:1.0.0 --name notes

# nasadenie
kubectl apply -f k8s/00-namespace.yaml
kubectl create secret generic notes-secret --from-literal=DB_PASSWORD=<heslo> -n notes-dev
kubectl apply -f k8s/
kubectl get pods -n notes-dev
```

Všetky Pody majú byť `Running` a `1/1`.

## Test

```powershell
# v druhom okne, nechať otvorené
kubectl port-forward svc/notes-api -n notes-dev 8083:80

# v prvom okne
curl.exe http://localhost:8083/readyz
Invoke-RestMethod -Method Post -Uri http://localhost:8083/api/notes -ContentType "application/json" -Body '{"text":"prva poznamka"}'
curl.exe http://localhost:8083/api/notes
```

`/readyz` má vrátiť `{"status":"ready"}` a v zozname má byť uložená poznámka.

## Čo je v klastri

- **API:** 2 repliky, image `notes-api:1.0.0` (multi-stage, 10 MB, beží ako non-root), nastavenia z ConfigMapy a heslo zo Secretu, readiness `/readyz`, liveness `/healthz`
- **PostgreSQL:** `postgres:16.16-trixie`, 1 replika, dáta na PVC 1 Gi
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

Zmazaním namespace sa zmažú aj dáta databázy.

Ak po vypnutí PC `kubectl` hlási `connection refused`, uzly klastra nebežia: `docker start notes-control-plane notes-worker notes-worker2`.

## Použitie AI

Kód appky vygenerovala AI (Claude) ako súčasť zadania. Pri DevOps časti som ju používal ako mentora na vysvetlenia a kontrolu, pri niektorých súboroch na opravu a na sformulovanie dokumentácie z mojich poznámok. Príkazy som spúšťal a overoval sám.

## Ďalej

- Ingress, Helm, bezpečnosť, CI/CD
