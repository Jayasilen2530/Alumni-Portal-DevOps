# Alumni Portal - DevOps deployment guide

This repository contains the original Django Alumni Portal plus starter
configuration for Docker Compose, Kubernetes, Jenkins and monitoring.

## Prerequisites
- Docker Engine and Docker Compose plugin
- Git
- For Kubernetes: a working cluster and kubectl
- For Kubernetes monitoring: Helm
- For Jenkins pipeline: Jenkins agent with Docker CLI/daemon and kubectl

## A. Run locally with Docker Compose
```bash
cp .env.example .env
```
Edit `.env`: set strong values for `SECRET_KEY`, `POSTGRES_PASSWORD` and
`GRAFANA_ADMIN_PASSWORD`. Use the same database password for `DB_PASSWORD`
and `POSTGRES_PASSWORD` if you edit both values in the file.

Start all services:
```bash
docker compose up --build -d
docker compose ps
docker compose logs -f web
```

Open:
- Alumni Portal: http://localhost:8000
- Grafana: http://localhost:3000
- Prometheus: http://localhost:9090

Stop:
```bash
docker compose down
```
To remove the database and monitoring data volumes as well (destructive):
```bash
docker compose down -v
```

## B. Kubernetes
Follow `k8s/README.md`. The sample manifests assume a cluster with a
default StorageClass and a Docker Hub image. Create the Kubernetes Secret
before starting the application.

## C. Jenkins
Configure these Jenkins credentials:
1. `dockerhub-credentials` - Username with password/access token.
2. `alumni-kubeconfig` - Secret file containing the cluster kubeconfig.
3. `alumni-django-secret-key` - Secret text credential.
4. `alumni-postgres-password` - Secret text credential.

The Jenkins agent must have Docker access and kubectl installed. The pipeline
builds/tests, pushes to Docker Hub and applies the Kubernetes manifests.

## D. Monitoring
- Docker Compose monitoring: see `monitoring/README.md`.
- Kubernetes monitoring: install `kube-prometheus-stack` using the Helm values
  file in `monitoring/kubernetes/`.

## Important deployment notes
- Do not commit `.env`, real passwords, tokens, kubeconfig files or private keys.
- The included manifests are a learning/development baseline, not a hardened
  production platform.
- PostgreSQL uses a PVC in Kubernetes. Arrange backups and test restore.
- Uploaded media uses an ephemeral Kubernetes volume in the sample deployment;
  use persistent/shared object storage before running multiple replicas.
- Django's current root URL is used for container probes; ensure it responds
  successfully in your target environment.
- SMTP is not configured by default; OTP emails print to the application logs.
- Validate the app and its tests in your environment before production use.
