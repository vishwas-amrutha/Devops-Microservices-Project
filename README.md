# DevOps Microservices Project — CI/CD & Observability on Kubernetes

A hands-on DevOps project built on the [OpenTelemetry Demo](https://github.com/open-telemetry/opentelemetry-demo) ("Astronomy Shop"): a polyglot microservices system used to practise containerisation, Kubernetes deployment, CI/CD automation, and end-to-end observability with OpenTelemetry, Prometheus, Grafana and Jaeger.

> **Attribution:** the application services are a fork of the upstream OpenTelemetry Demo (Apache 2.0) — credit to the OpenTelemetry team and contributors. My work in this repository is the DevOps layer: the CI/CD pipeline, container build/publish automation, and Kubernetes manifest management described below.

![Kubernetes](https://img.shields.io/badge/Kubernetes-Manifests-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose%20%2B%20Hub-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-Traces%20%2B%20Metrics-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-F46800?style=flat-square&logo=grafana&logoColor=white)

## Architecture

```mermaid
flowchart LR
    User[User / load generator] --> Proxy[Frontend proxy]
    Proxy --> FE[Frontend]
    FE --> Cart[Cart]
    FE --> Catalog[Product catalog]
    FE --> Checkout[Checkout]
    Checkout --> Payment[Payment]
    Checkout --> Shipping[Shipping]
    Checkout --> Email[Email]
    Checkout --> Currency[Currency]
    FE --> Rec[Recommendation]
    FE --> Ads[Ad service]
    Cart --> Valkey[(Valkey)]
    Checkout --> Kafka[(Kafka)]
    Kafka --> Accounting[Accounting]
    Kafka --> Fraud[Fraud detection]
    subgraph Observability
        OTel[OTel Collector] --> Jaeger[Jaeger traces]
        OTel --> Prom[Prometheus metrics]
        Prom --> Grafana[Grafana dashboards]
        OTel --> OpenSearch[OpenSearch logs]
    end
    FE -. telemetry .-> OTel
    Checkout -. telemetry .-> OTel
    Catalog -. telemetry .-> OTel
```

Roughly 20 services (Go, Java, Python, Node.js, .NET, Rust, C++, PHP, Ruby, Elixir across the upstream demo) communicate over gRPC/HTTP, with Kafka for asynchronous order processing and feature flags via flagd.

## What I built in this repo

**CI/CD pipeline (`.github/workflows/ci.yaml`)** — on pull requests to `main`, for the product-catalog service:

1. **Build & test** — Go 1.22 build plus `go test ./...`.
2. **Code quality** — golangci-lint.
3. **Containerise & publish** — Docker image built and pushed to Docker Hub, tagged with the workflow run ID.
4. **GitOps-style manifest update** — a follow-up job rewrites the image tag in `kubernetes/productcatalog/deploy.yaml` and commits it back, keeping the desired state in Git in sync with the latest published image.

**Deployment assets used and managed:**

- `kubernetes/` — per-service Kubernetes manifests (deployments, services, service account) plus a `complete-deploy.yaml` for the full stack.
- `docker-compose.yml` (and minimal/test variants) — full local stack including the observability backends.
- `src/otel-collector`, `src/prometheus`, `src/grafana`, `src/jaeger`, `src/opensearch` — telemetry pipeline configuration: services emit traces/metrics/logs to the OpenTelemetry Collector, which routes them to Jaeger, Prometheus/Grafana and OpenSearch.

## Run it

**Docker Compose (full stack with observability):**

```bash
docker compose up
# Storefront: http://localhost:8080
# Grafana:    http://localhost:8080/grafana
# Jaeger UI:  http://localhost:8080/jaeger/ui
```

**Kubernetes:**

```bash
kubectl apply -f kubernetes/complete-deploy.yaml
kubectl get pods
```

## Key learnings

- **Operating a real microservices topology:** service discovery, inter-service gRPC contracts, and debugging failures that only appear across service boundaries.
- **Observability as a system:** how the OpenTelemetry Collector decouples instrumentation from backends, and how traces (Jaeger), metrics (Prometheus/Grafana) and logs (OpenSearch) complement each other during incident investigation.
- **CI/CD for containers:** gating image publication on build + tests + lint, immutable per-run image tags, and updating Kubernetes manifests from CI so Git remains the source of truth for what is deployed.
- **Configuration management:** environment-based config across Compose and Kubernetes, and feature-flag-driven behaviour with flagd.

## Upstream

Application code: [open-telemetry/opentelemetry-demo](https://github.com/open-telemetry/opentelemetry-demo), licensed under Apache 2.0. See [opentelemetry.io/docs/demo](https://opentelemetry.io/docs/demo/) for upstream documentation.

---

DevOps layer by [Vishwas Amrutha](https://github.com/vishwas-amrutha) · [LinkedIn](https://linkedin.com/in/vishwas-amrutha)
