# Kubernetes deployment

## 1. Build and push the image
Build the Docker image and push it to your Docker Hub account. Replace
`DOCKERHUB_USERNAME` in `deployment.yaml` with your Docker Hub username.

## 2. Create namespace and configuration
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
```

## 3. Create secrets (do not commit real values)
Run from a terminal. Replace the example values:
```bash
kubectl create secret generic alumni-secrets -n alumni \
  --from-literal=DJANGO_SECRET_KEY='replace-with-a-long-random-secret' \
  --from-literal=POSTGRES_PASSWORD='replace-with-a-strong-password'
```

## 4. Deploy PostgreSQL and the application
```bash
kubectl apply -f k8s/postgres-pvc.yaml
kubectl apply -f k8s/postgres-deployment.yaml
kubectl apply -f k8s/postgres-service.yaml
kubectl rollout status deployment/postgres -n alumni

kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl rollout status deployment/alumni-web -n alumni
```

## 5. Open the application locally
```bash
kubectl port-forward -n alumni svc/alumni-web 8000:80
```
Then visit http://localhost:8000.

Notes:
- This uses a single-replica PostgreSQL Deployment and one PVC for a learning
  environment. For production, use a managed database or a properly designed
  PostgreSQL StatefulSet/backup strategy.
- The sample Deployment starts with one replica because the image runs Django migrations at container startup. Before scaling to multiple replicas, move migrations into a one-off Kubernetes Job or CI/CD step.
- The sample media volume is ephemeral. Configure persistent shared storage
  before relying on uploaded resumes in a multi-replica deployment.
- Configure a real domain, HTTPS, restricted ALLOWED_HOSTS, storage and
  resource limits before production use.
