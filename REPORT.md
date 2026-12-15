# Task Tracker Technical Report

## Architecture

The task tracker is a two-tier application. FastAPI serves the HTTP API,
and PostgreSQL stores the tasks. In Minikube, a ClusterIP Service routes
requests to two API replicas. Both replicas use the same PostgreSQL
Service and database. For access from the host, I forwarded a local port
to the API Service.

```mermaid
flowchart TD
    CI["GitHub Actions: lint, test, build, scan"] --> GHCR["GHCR: scanned API image"]
    Host["Host browser or PowerShell"] -->|Port-forward| APIService["Task tracker Service"]
    APIService --> API["FastAPI Deployment: two replicas"]
    GHCR -->|Image pull| API
    API --> DBService["PostgreSQL Service"]
    DBService --> DB["PostgreSQL pod"]
    DB --> PVC["PersistentVolumeClaim: 1 GiB"]
```

## Engineering choices

The API uses the official `python:3.13-slim-trixie` base image. A
single-stage build is sufficient because the application uses prebuilt
Python packages and has no separate compilation stage. The image
installs the API's runtime dependencies, copies the application code,
and runs under UID 10001. The build context excludes the local `.env`
file and development files.

Kubernetes stores the database host, port, database name, and username
in a ConfigMap. A locally created Secret supplies the database password
to PostgreSQL and the API. The repository contains a Secret template
with a placeholder. The API's `/healthz` endpoint checks liveness, while
`/ready` checks that the API can reach PostgreSQL. Both API replicas have
explicit CPU and memory requests and limits.

The PostgreSQL pod mounts a 1 GiB claim supplied by Minikube's default
StorageClass. The claim lets a replacement PostgreSQL pod use the
existing data directory. This project uses one PostgreSQL replica, so a
database restart can temporarily interrupt database-backed requests.

## Failure and recovery verification

- **CI failure gate (evidence 05–08).** I temporarily changed the expected
  liveness response in a test from HTTP 200 to HTTP 418. Pytest failed in
  GitHub Actions, and the workflow stopped before building the image.
  After restoring the test, the workflow passed. A successful `main` run
  scanned the image with Trivy and published it to GHCR with the commit
  SHA as its tag.
- **API availability and self-healing (evidence 14–15).** While making
  repeated `GET /tasks` requests through the Kubernetes Service, I
  deleted one API pod. The observed requests returned HTTP 200 before
  and after the deletion. Kubernetes created a replacement pod and
  restored the Deployment to two ready replicas.
- **Database persistence (evidence 13 and 16).** I created task ID 1,
  `Kubernetes persistence check`, before restarting PostgreSQL. The
  replacement database pod became ready, the `postgres-data` claim
  remained bound, and the API returned the same task ID and title.

## Operational observations

The first publish attempt on `main` authenticated to GHCR and uploaded
the image layers, but the registry denied the push before Docker
reported a digest. I checked the package's Actions access and confirmed
that the repository had Write access. After rerunning the workflow, the
publish job succeeded and the package page showed the expected commit
SHA tag.

In Kubernetes, `kubectl describe deployment task-tracker` showed two
desired and two available replicas. Its `ScalingReplicaSet` event
recorded the controller scaling the ReplicaSet from zero to two
replicas. That event explained the initial scale-up, and the replica
counts confirmed the Deployment reached the requested state
(evidence 17).