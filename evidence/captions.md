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

## 05 - CI pipeline passes

File: 05-ci-pass.png

The GitHub Actions run on main passed linting, testing, image building,
and vulnerability scanning. The publishing job then pushed the scanned
image to GHCR.

## 06 - Pipeline gate blocks failure

File: 06-ci-fail-gate.png

An intentionally incorrect expected status code caused the liveness
test to fail. The workflow stopped before the image build, showing
that a failed test blocks later steps.

## 07 - Vulnerability scan

File: 07-security-scan.png

Trivy scanned the built API image and reported findings by severity.
The separate critical-vulnerability check passed, allowing the
main-branch workflow to publish the image.

## 08 - Published image

File: 08-registry-image.png

GitHub Container Registry lists the task tracker image with the full
commit SHA tag for the verified main-branch build.

## 09 - Cluster ready

File: 09-cluster-ready.png

Minikube v1.39.0 is installed, and kubectl shows the local Minikube node
in Ready status running Kubernetes v1.37.0.

## 10 - Kubernetes workloads and Services are running

File: 10-k8s-running.png

The task tracker Deployment has two ready API replicas, and PostgreSQL
has one ready replica. The task-tracker and postgres ClusterIP Services
provide internal access to the application and database.

## 11 - ConfigMap and Secret are present

File: 11-config-secret.png

The task-tracker-config ConfigMap and task-tracker-db Secret exist in the
task-tracker namespace. The commands show the resource names without
displaying the database password.

## 12 - Health probes and resource settings

File: 12-probes-resources.png

The API Deployment uses /healthz for liveness and /ready for database-aware
readiness. The Deployment also defines CPU and memory requests and limits
for each API replica.

## 13 - PostgreSQL volume is bound and test data is saved

File: 13-pvc-bound.png

The postgres-data claim is Bound to a 1 GiB volume. Before restarting
PostgreSQL, the API created task ID 1, "Kubernetes persistence check,"
as the record to retrieve after recovery.

## 14 - API remains available during pod deletion

File: 14-zero-downtime.png

Repeated GET /tasks requests through the Kubernetes Service returned
HTTP 200 before and after one API pod was deleted. The API remained
reachable during the observed test.

## 15 - Kubernetes restores the API replica count

File: 15-self-healing.png

After one API pod was deleted, Kubernetes created a replacement pod
ending in h65h8. The task-tracker Deployment returned to 2/2 ready
replicas, with both pods running.

## 16 - Data persists after PostgreSQL restart

File: 16-data-persistence.png

Kubernetes replaced the PostgreSQL pod during a successful restart.
The postgres-data claim remained Bound, and the API retrieved the
original task (ID 1, "Kubernetes persistence check") after recovery.

## 17 - Inspect deployment status and scaling events

File: 17-operations.png

The kubectl describe output shows two desired and two available API
replicas. The ScalingReplicaSet event records the deployment controller
scaling the ReplicaSet from zero to two replicas.