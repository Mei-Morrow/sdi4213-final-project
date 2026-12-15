# DevOps Final Project: Task Tracker

A small FastAPI and PostgreSQL task tracker demonstrating automated
testing, secure containerization, CI/CD, and local Kubernetes deployment.

## Planned architecture

- FastAPI application with two Kubernetes replicas
- PostgreSQL datastore backed by a PersistentVolumeClaim
- Kubernetes Services, ConfigMap, and Secret
- Application liveness and database-aware readiness endpoints
- GitHub Actions for linting, tests, vulnerability scanning, and GHCR publishing

## Verified development environment

- Windows with PowerShell
- Git 2.55.0.windows.3
- Python 3.13.3
- Docker Desktop 4.99.0
- Docker Engine 29.9.3 using Linux containers
- kubectl 1.36.1
- Minikube 1.39.0 using the Docker driver
- Kubernetes 1.37.0

## Run the API and PostgreSQL in Docker

If the API is running directly through Uvicorn, stop it with Ctrl+C first.

```powershell
docker compose up -d --build --wait
Invoke-RestMethod http://127.0.0.1:8000/ready
docker compose exec api id
```

Open http://127.0.0.1:8000/docs to use the containerized API.
Run `docker compose stop` to stop both services and preserve the database volume.

## Project status

## Local development

Run these commands in PowerShell from the repository's root folder.
Docker Desktop must be running with Linux containers enabled.

### First-time setup

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe setup_env.py
docker compose up -d --wait db
```

The setup script generates a local .env file with a random database
password. This file is ignored by Git. PostgreSQL is available locally
on port 5433 and stores data in a named Docker volume.

### Start the application

```powershell
docker compose up -d --wait db
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

Open http://127.0.0.1:8000/docs to create and list tasks.

- POST /tasks creates a task.
- GET /tasks retrieves saved tasks.
- GET /healthz reports application liveness.
- GET /ready checks the database connection.

### Tests and linting

With PostgreSQL running, execute these commands in another terminal:

```powershell
.\.venv\Scripts\python.exe -m pytest -v
.\.venv\Scripts\python.exe -m ruff check app tests setup_env.py
```

The tests use the local database and remove the task created by the
task creation/retrieval test.

### Stop local development

Stop the API with Ctrl+C in its terminal, then run:

```powershell
docker compose stop
```

This preserves the database volume and saved tasks.

## Project status

## CI/CD and published image

GitHub Actions runs Ruff, the PostgreSQL-backed pytest suite, a Docker
image build, and a Trivy vulnerability scan on pull requests and pushes
to `main`. A critical vulnerability blocks publishing. Successful runs
on `main` publish the scanned image to GitHub Container Registry (GHCR)
using the full commit SHA as the tag.

The Kubernetes manifests use the public image from the verified
deployment. To pull it directly:

```powershell
docker pull ghcr.io/mei-morrow/sdi4213-final-project:e45b83d1497c79e9bfc5f4e6942b0666db5005e8
```

Minikube pulls this image automatically during deployment.

## Deploy to Minikube

Run the commands in PowerShell from the root of a clone of this
repository. Start Docker Desktop with Linux containers enabled first.
The deployment was verified with Minikube v1.39.0, the Docker driver,
Kubernetes v1.37.0, and kubectl v1.36.1.

```powershell
minikube start --driver=docker
kubectl config current-context
kubectl wait --for=condition=Ready node/minikube --timeout=180s
kubectl get storageclass
```

Confirm the context is `minikube` and `standard` is the default
StorageClass.

### Create the namespace and database Secret

Run this block once per fresh deployment. The command generates the
password locally and passes it to Kubernetes without printing it.
`k8s/secret-template.yaml` documents the Secret name and expected key.

```powershell
kubectl create namespace task-tracker
$dbPassword = [guid]::NewGuid().ToString('N') + [guid]::NewGuid().ToString('N')
kubectl -n task-tracker create secret generic task-tracker-db --from-literal="POSTGRES_PASSWORD=$dbPassword"
Remove-Variable dbPassword
```

On an existing deployment, reuse the Secret. PostgreSQL initializes
its password when the data directory is first created, so replacing the
Secret alone does not change the password on an existing volume.

### Apply and verify the deployment

```powershell
kubectl apply -k k8s/
kubectl -n task-tracker rollout status deployment/postgres --timeout=180s
kubectl -n task-tracker rollout status deployment/task-tracker --timeout=180s
kubectl -n task-tracker get deployments,pods,services,pvc
```

Expect one ready PostgreSQL replica, two ready API replicas, two
ClusterIP Services, and the `postgres-data` claim in `Bound` status.

### Access the API

In one terminal, run:

```powershell
kubectl -n task-tracker port-forward svc/task-tracker 8080:80
```

Leave that terminal running. Open `http://127.0.0.1:8080/docs` to create
and list tasks, or verify the API from a second PowerShell terminal:

```powershell
Invoke-RestMethod http://127.0.0.1:8080/healthz
Invoke-RestMethod http://127.0.0.1:8080/ready
$task = @{ title = "Verify Kubernetes deployment" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8080/tasks -ContentType 'application/json' -Body $task
Invoke-RestMethod http://127.0.0.1:8080/tasks
```

### Inspect and stop the deployment

```powershell
kubectl -n task-tracker logs -l app=task-tracker --tail=12 --prefix
kubectl -n task-tracker describe deployment task-tracker
```

Press Ctrl+C in the port-forward terminal when you are finished. Run
`minikube stop` to stop the local cluster while keeping its state. To
remove the entire Minikube cluster and its stored data, run
`minikube delete -p minikube`.

## Project evidence

See [milestone captions](evidence/captions.md) for screenshots 01–17
and the [technical report](REPORT.md) for architecture, engineering
choices, and recovery results.