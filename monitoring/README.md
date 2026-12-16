# Monitoring

## Docker Compose monitoring
The root `docker-compose.yml` starts Prometheus, Grafana, Node Exporter,
cAdvisor and PostgreSQL Exporter along with the Alumni Portal and PostgreSQL.

Open:
- Grafana: http://localhost:3000
- Prometheus: http://localhost:9090
- Node Exporter metrics: http://localhost:9100/metrics
- cAdvisor: http://localhost:8081
- PostgreSQL Exporter metrics: http://localhost:9187/metrics

Grafana is preconfigured with Prometheus as its default data source.
Import a community dashboard for Node Exporter and cAdvisor, or build
dashboards using PromQL. Change Grafana credentials in `.env`.

## Kubernetes monitoring
For Kubernetes, use the maintained Prometheus Community `kube-prometheus-stack`
Helm chart. It installs Prometheus, Grafana, Node Exporter and kube-state-metrics,
and configures Kubernetes scrape targets (including kubelet/cAdvisor metrics).

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
helm install monitoring prometheus-community/kube-prometheus-stack   --namespace monitoring   --values monitoring/kubernetes/kube-prometheus-stack-values.yaml
```

Check:
```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

Port-forward Grafana:
```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

The chart's default Grafana admin username is `admin`; retrieve its generated
password with the chart's documented Kubernetes Secret command. Do not commit
real passwords or Kubernetes secrets to Git.
