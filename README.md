<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.webp"><img src=".github/assets/banner-light.webp" alt="Kubernetes lab: deployment, autoscaling, observability and network security" width="100%"></picture>
</p>

Coursework for the Kubernetes module of the ESME engineering course (November 2025). A small Node.js app is
containerised, deployed on a cluster with autoscaling and zero-downtime updates, then extended with monitoring,
alerting, centralised logging and network isolation. The lab also includes **repairing a deliberately broken
deployment** (`broken-complex-app.yaml` → `k8s/fixed-complex-app.yaml`).

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/app-dark.webp"><img src=".github/assets/app-light.webp" alt="The deployed app, version 2.0" width="720"></picture></p>

## What is deployed

```mermaid
flowchart LR
  U["User"] --> IN["Ingress<br/>esme-tp-julesmlrd.local"]
  IN --> SVC["Service<br/>ClusterIP"]
  SVC --> P1["Pod"]
  SVC --> P2["Pod"]
  HPA["HPA<br/>2 to 10 replicas<br/>at 70 % CPU"] -.scales.-> DEP["Deployment esme-app<br/>image julesmlrd/esme-app:v2.0"]
  DEP --- P1
  DEP --- P2
  CM["ConfigMap"] -.env.-> DEP
  P1 -. metrics .-> PR["Prometheus"] --> GR["Grafana"]
  PR --> AM["AlertManager<br/>5 alerts"]
  P1 -. logs .-> FL["Fluentd<br/>DaemonSet"] --> ES["Elasticsearch"] --> KB["Kibana"]
```

| Manifest | Purpose |
|---|---|
| `namespace.yaml`, `configmap.yaml` | Isolated namespace and environment configuration |
| `deployment.yaml` | Deployment with resource limits, liveness and readiness probes, rolling update to v2.0 |
| `service-clusterip.yaml`, `service-loadbalancer.yaml`, `ingress.yaml` | Internal service, external access and host-based routing |
| `hpa.yaml` | Horizontal Pod Autoscaler, 2 to 10 replicas at 70 % CPU |
| `monitoring-prometheus.yaml`, `monitoring-grafana.yaml` | Metrics collection (with its ServiceAccount and ClusterRole) and dashboards |
| `alerting-alertmanager.yaml` | Alerts on memory, CPU, frequent restarts, replica mismatch and unreachable endpoints |
| `logging-fluentd.yaml` | Log collection on every node, stored in Elasticsearch and explored in Kibana |
| `security-networkpolicies.yaml` | 9 network policies: deny by default, then allow only the flows that are needed |

The full report, with the troubleshooting steps and the disaster-recovery plan, is in `TP-RENDU-FINAL.docx` (French).

## Run it

```bash
docker build -t julesmlrd/esme-app:v2.0 .
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
kubectl get pods,svc,hpa -n esme-tp-julesmlrd
```

The app answers on `/`, `/health` and `/info`.

<details>
<summary>🇫🇷 En bref</summary>

TP Kubernetes de l'ESME (novembre 2025) : une application Node.js conteneurisée, déployée avec autoscaling (HPA) et
mise à jour progressive, la réparation d'un déploiement volontairement cassé, puis des extensions : Prometheus et
Grafana, AlertManager (5 alertes), journalisation centralisée Fluentd, Elasticsearch et Kibana, et 9 NetworkPolicies
(tout refuser par défaut). Rapport complet : `TP-RENDU-FINAL.docx`.

</details>
