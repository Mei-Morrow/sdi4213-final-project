# Milestone Evidence
## 01 - Local application works

File: 01-local-app.png

The local FastAPI application retrieves the previously created task
"Verify local PostgreSQL storage" through GET /tasks. The HTTP 200
response and saved record demonstrate successful reading of data
written to PostgreSQL.

## 02 - Automated tests pass

File: 02-tests-pass.png

All 10 automated tests pass using pytest. The tests verify application
information, liveness, database-aware readiness, rejection of invalid
task titles, task creation and retrieval through PostgreSQL, and safe
HTTP 503 responses during a simulated database outage.

## 03 - Application image built

File: 03-image-build.png

Docker Compose successfully builds the FastAPI application image.
The local image listing shows sdi4213-task-tracker tagged as 0.1.0.

## 04 - Application container runs as non-root

File: 04-nonroot.png

Running `id` inside the API container shows UID 10001 (appuser),
confirming that the container runs as a non-root user.

## 09 - Cluster ready

File: 09-cluster-ready.png

Minikube v1.39.0 is installed, and kubectl shows the local Minikube node
in Ready status running Kubernetes v1.37.0.