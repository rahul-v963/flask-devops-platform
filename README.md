# Flask DevOps Platform

A hands-on DevOps project demonstrating how to build, test, secure, deploy, monitor, scale, and troubleshoot a containerized Flask API using Docker, Kubernetes, GitHub Actions, Helm, and Argo CD.

The project focuses on practical engineering concepts including container security, software supply-chain security, GitOps reconciliation, Kubernetes networking, autoscaling, monitoring, alert rules, and application resilience.

**Status:** Core application, CI/CD, Kubernetes deployment, GitOps, monitoring, alert rules, and resilience testing are implemented. Alertmanager email/Slack notification delivery remains in progress.

## Table of Contents

- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Application](#application)
- [CI/CD and Supply-Chain Security](#cicd-and-supply-chain-security)
- [Kubernetes Deployment](#kubernetes-deployment)
- [GitOps with Argo CD](#gitops-with-argo-cd)
- [Monitoring and Alerting](#monitoring-and-alerting)
- [Security](#security)
- [Resilience Testing](#resilience-testing)
- [Repository Structure](#repository-structure)
- [Local Development](#local-development)
- [Kubernetes Validation](#kubernetes-validation)
- [Pending Work](#pending-work)
- [Key Learnings](#key-learnings)

## Architecture

### CI/CD and GitOps

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    +--> Ruff
    +--> Pytest
    +--> Docker build
    +--> Trivy vulnerability scan
    +--> Syft SBOM generation
    +--> Cosign image signing
    |
    v
Docker Hub
    |
    v
Resolve image digest
    |
    v
Update Helm values in Git
    |
    v
Argo CD detects desired-state change
    |
    v
Helm chart
    |
    v
Kubernetes Deployment
    |
    v
Flask API Pods
```

### Application traffic

```text
Client
  |
  | HTTPS: flask.test
  v
NGINX Ingress Controller
  |
  v
Ingress resource
  |
  v
ClusterIP Service
  |
  v
EndpointSlice
  |
  v
Ready Flask API Pods
  |
  v
Gunicorn :8000
  |
  v
Flask application
```

The local environment uses a self-signed TLS certificate. HTTPS terminates at the NGINX Ingress Controller, which forwards requests to the application Service.

### Monitoring

```text
Flask API
    |
    | /metrics
    v
Kubernetes Service
    |
    v
ServiceMonitor
    |
    v
Prometheus
    |
    +--> PrometheusRule
    |
    v
Alertmanager
    |
    v
Email / Slack notification
       [Pending]

Grafana queries Prometheus for dashboards.
```

## Technology Stack

| Area | Tools |
|---|---|
| Application | Python, Flask, Gunicorn |
| Testing and code quality | Pytest, Ruff |
| Containerization | Docker |
| Image security | Trivy |
| SBOM | Syft, CycloneDX |
| Image signing | Cosign |
| Registry | Docker Hub |
| Orchestration | Kubernetes, Minikube |
| Packaging | Helm |
| Ingress and TLS | NGINX Ingress Controller, Kubernetes TLS Secret |
| GitOps | Argo CD |
| Autoscaling | Horizontal Pod Autoscaler |
| Metrics and dashboards | Prometheus, Grafana |
| Alert rules | PrometheusRule, Alertmanager |
| Policy enforcement | NetworkPolicy, Kyverno |
| CI/CD | GitHub Actions |

## Application

The Flask API is packaged in a Docker image and served using Gunicorn.

| Endpoint | Purpose |
|---|---|
| `/` | Application information and environment |
| `/health` | Liveness health check |
| `/ready` | Readiness check |
| `/version` | Application version |
| `/metrics` | Prometheus application metrics |

The application exports request counters and request-duration histograms using `prometheus-client`.

## CI/CD and Supply-Chain Security

The GitHub Actions pipeline automates the application delivery process.

1. Run linting and automated tests.
2. Build the Docker image.
3. Scan the image using Trivy.
4. Generate an SBOM using Syft.
5. Sign the image using Cosign.
6. Push the image to Docker Hub.
7. Resolve the image digest.
8. Update the Helm chart's image digest in Git.

### Security tools

- **Trivy:** identifies known vulnerabilities in the container image.
- **Syft:** generates a software bill of materials in CycloneDX JSON format.
- **Cosign:** signs the container image to support integrity verification.
- **Immutable image digest:** identifies the exact image version selected for deployment.

These controls improve traceability and reduce risk; they do not guarantee that an image is completely vulnerability-free.

## Kubernetes Deployment

The application runs in the `flask-prod` namespace on a local Minikube cluster.

### Workload and networking

- Deployment maintains the desired number of replicas.
- Service provides stable internal connectivity.
- EndpointSlice tracks eligible backend endpoints.
- Ingress routes requests for `flask.test`.
- NGINX Ingress Controller handles HTTP/HTTPS routing.
- NetworkPolicy restricts permitted ingress traffic.
- ConfigMap and Secret resources separate application configuration from sensitive data.

### Reliability and scaling

- Two minimum application replicas under normal conditions.
- Liveness and readiness probes.
- CPU and memory requests and limits.
- HPA with a minimum of two and maximum of four replicas.
- RollingUpdate deployment strategy.
- Non-root container execution.
- Read-only root filesystem with a writable `/tmp` `emptyDir` volume.
- Dedicated application ServiceAccount without unnecessary additional Kubernetes RBAC permissions.

### Policy enforcement

Kyverno is used to practise Kubernetes policy enforcement. NetworkPolicy is used to control which network sources can communicate with the selected application Pods and ports.

## GitOps with Argo CD

Argo CD continuously reconciles the cluster with the desired state stored in Git.

The project uses an App-of-Apps arrangement:

- A root Application discovers child Application definitions.
- The child Application points to the Flask Helm chart.
- Automated synchronization and self-healing are enabled.
- Pruning is disabled in the current configuration.

### GitOps validation

The project includes tests involving manual changes to live Kubernetes resources.

Examples include:

- Changing a ConfigMap value.
- Setting an invalid image.
- Introducing an invalid readiness probe.
- Observing Argo CD detect drift and restore the Git-defined configuration.

These exercises demonstrate the difference between desired state in Git and actual state in Kubernetes.

## Monitoring and Alerting

The Flask API exposes metrics at `/metrics`. A ServiceMonitor selects the application Service and configures Prometheus scraping.

### Grafana dashboard

The dashboard includes queries for:

- Request rate.
- Request rate by endpoint.
- HTTP 4xx and 5xx responses.
- Prometheus target availability.
- 95th-percentile request latency.

Example request-rate query:

```promql
sum(rate(flask_api_requests_total[5m]))
```

Example p95 latency query, in milliseconds:

```promql
histogram_quantile(
  0.95,
  sum by (le) (
    rate(flask_api_request_duration_seconds_bucket[5m])
  )
) * 1000
```

### Prometheus alert rules

The following rules have been configured:

| Alert | Condition |
|---|---|
| `FlaskAPIUnavailable` | All application scrape targets are unavailable for the configured duration |
| `FlaskAPIHighErrorRate` | The 5xx error rate exceeds 5% for the configured duration |
| `FlaskAPIHighLatency` | p95 latency exceeds 500 milliseconds for the configured duration |

**Notification status:** The alert rules are configured, but email or Slack notification delivery has not yet been completed and verified end to end.

## Security

| Layer | Implemented controls |
|---|---|
| Code quality | Ruff and Pytest |
| Image scanning | Trivy |
| Software inventory | Syft SBOM |
| Image integrity | Cosign signing |
| Container runtime | Non-root user |
| Filesystem | Read-only root filesystem and writable temporary volume |
| Linux privileges | Privilege escalation disabled; capabilities dropped |
| Application networking | NetworkPolicy |
| Configuration | ConfigMap and Secret separation |
| Kubernetes policies | Kyverno |
| Transport | HTTPS at the ingress layer |
| Deployment | Immutable image digest and Argo CD reconciliation |

Private signing keys and TLS private keys must not be committed to the public repository. Keep credentials out of source control and configure appropriate access controls for any secrets used by CI/CD.

## Resilience Testing

The following scenarios have been exercised:

1. **Pod self-healing:** deleting an application Pod and observing the Deployment replace it.
2. **Service availability:** sending 30 HTTPS health requests during a Pod deletion test; all 30 returned HTTP 200.
3. **Failed rollout:** deploying an invalid image digest and observing the new ReplicaSet fail while existing replicas continued serving traffic.
4. **Readiness failure:** introducing an invalid readiness path and verifying GitOps recovery.
5. **GitOps drift:** modifying a live ConfigMap and observing Argo CD restore the desired value.
6. **Autoscaling:** generating CPU load, observing scale-out to four replicas, then observing scale-down after removing the load.
7. **Monitoring troubleshooting:** tracing missing metrics through the metrics endpoint, Service, EndpointSlice, ServiceMonitor, Prometheus targets, and NetworkPolicy.

These exercises demonstrate practical troubleshooting across application, networking, monitoring, security, and deployment layers.

## Repository Structure

```text
flask-devops-platform/
├── .github/
│   └── workflows/
├── app/
├── argocd/
├── certs/                 # Local TLS certificate material
├── docs/
├── helm/
├── k8s/
│   ├── kyverno/
│   ├── monitoring/
│   ├── networkpolicy/
│   └── rbac/
├── scripts/
├── security/
│   └── reports/
├── tests/
├── Dockerfile
├── pyproject.toml
├── requirements.txt
├── requirements-dev.txt
├── rendered.yaml          # Rendered Kubernetes manifests
└── README.md
```

The Helm chart is the primary application packaging path used by Argo CD. The `k8s/` directory contains supporting Kubernetes manifests and configuration. Review individual files to determine which are actively reconciled and which are retained for standalone testing or reference.

Generated reports and SBOM files may be excluded from Git by `.gitignore`; they can be generated during the build or scanning workflow.

## Local Development

### Prerequisites

- Python 3.12
- Docker
- Git
- `kubectl`
- Minikube
- Helm

### Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

### Run the API locally

```bash
gunicorn --bind 127.0.0.1:8000 app.routes:app
```

Test the endpoints in another terminal:

```bash
curl http://127.0.0.1:8000/
curl http://127.0.0.1:8000/health
curl http://127.0.0.1:8000/ready
curl http://127.0.0.1:8000/version
curl http://127.0.0.1:8000/metrics
```

### Run code-quality checks

```bash
ruff check .
pytest
```

## Kubernetes Validation

Inspect the application:

```bash
kubectl -n flask-prod get deployment,pods,svc,ingress
kubectl -n flask-prod get endpointslices
kubectl -n flask-prod get hpa
kubectl -n flask-prod get networkpolicy
```

Check rollout status:

```bash
kubectl -n flask-prod rollout status deployment/flask-devops-api
kubectl -n flask-prod describe deployment flask-devops-api
```

Test HTTPS in the local environment:

```bash
curl -k https://flask.test/health
curl -k https://flask.test/version
curl -k https://flask.test/metrics
```

The `-k` option skips certificate verification and is used for the local self-signed certificate. It is not a recommended production client configuration.

Inspect monitoring resources:

```bash
kubectl -n flask-prod get servicemonitor,prometheusrule
kubectl -n monitoring get pods
```

Inspect Argo CD applications:

```bash
kubectl -n argocd get applications
```

## Pending Work

- [ ] Configure an Alertmanager email or Slack receiver.
- [ ] Configure notification credentials securely.
- [ ] Trigger a controlled test alert and verify end-to-end delivery.
- [ ] Document the notification configuration and troubleshooting procedure.
- [ ] Capture final architecture and monitoring screenshots.
- [ ] Add a concise operational runbook.

### Optional future enhancements

- OpenTelemetry distributed tracing.
- Centralized log aggregation with Loki.
- Progressive delivery and canary deployments.
- Persistent storage exercises using PV, PVC, and StorageClass.

These are future enhancements, not prerequisites for documenting the current implementation.

## Key Learnings

This project provides hands-on experience with:

- Python API development and automated testing.
- Container image creation and security scanning.
- SBOM generation and image signing.
- Kubernetes workloads, networking, configuration, and security.
- Helm chart packaging.
- GitOps reconciliation with Argo CD.
- Metrics collection and dashboards with Prometheus and Grafana.
- Autoscaling and resilience testing.
- Troubleshooting failed rollouts, network restrictions, and configuration drift.

## Author

**Rahul V**

GitHub: [rahul-v963](https://github.com/rahul-v963)

Repository: [flask-devops-platform](https://github.com/rahul-v963/flask-devops-platform)
