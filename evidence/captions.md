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