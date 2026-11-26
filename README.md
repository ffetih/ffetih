# Fatih Şahin

Backend and cloud-native software engineer focused on distributed consistency, event-driven
microservices, modular monolith architecture, Kubernetes GitOps, and security-by-default systems.

[LinkedIn](https://www.linkedin.com/in/fatihfetih/) · [FF E-Commerce Docs](https://ffetih.github.io/ff-ecommerce-docs/ff-ecommerce/index.html) · [FF Logistic Docs](https://ffetih.github.io/ff-logistic-docs/)

---

## Featured Projects

### 1. FF E-Commerce — Distributed Order-to-Delivery System

Independent microservices (`catalog`, `customer`, `order`, `payment`, `shipping`, and a routing-only
`gateway`), each with its own PostgreSQL database, communicating over Apache Kafka. Built to stay
consistent when messages arrive late, twice, or not at all.

| Repository | Scope | Stack |
| --- | --- | --- |
| [ff-ecommerce](https://github.com/ffetih/ff-ecommerce) | Microservices backend, saga hardening, double-entry payments ledger, Testcontainers & E2E suites | Java 25, Spring Boot 4.2, Kafka 4, PostgreSQL 17, Keycloak 26 |
| [ff-ecommerce-docs](https://ffetih.github.io/ff-ecommerce-docs/ff-ecommerce/index.html) | Role-based documentation site (9 ADRs, 10 failure stories, live drills, runbooks) | Antora, AsciiDoc, Graphviz, PlantUML |
| [ff-ecommerce-ui](https://github.com/ffetih/ff-ecommerce-ui) | Storefront & back-office console with PKCE auth, Protocol Inspector, and two-tier Playwright E2E | React 19, TypeScript, Vite, `oidc-client-ts`, Playwright |

Highlights:
- Transactional outbox with ordered relay, idempotent inbox with retention guards, choreographed stock/shipping saga (ADR-0007), and orchestrated payments with a double-entry ledger (ADR-0009).
- Every service is an OAuth2 resource server with audience validation and enforced deny-by-default rules (ADR-0008); browser login uses Keycloak Authorization Code + PKCE (`S256`) with in-memory tokens.
- Verified with Testcontainers integration tests against real PostgreSQL and Kafka, concurrency race tests, live break-it drills, and Playwright suites.

---

### 2. FF Logistic — Modular Monolith vs. Microservices, Measured on Kubernetes

One multi-tenant logistics product (`warehousing`, `transportation`, `routing`, `standards`) written
once as hexagonal domain jars, wired twice — as a **Spring Modulith** and as **microservices** —
deployed on one Kubernetes GitOps platform behind a single-commit switch, and measured under load
and failure.

| Repository | Scope |
| --- | --- |
| [ff-logistic-docs](https://ffetih.github.io/ff-logistic-docs/) | Live documentation hub, architecture, ADRs, and k6 benchmark / failure comparison |
| [ff-logistic-runtime](https://github.com/ffetih/ff-logistic-runtime) | k3d cluster, Argo CD App-of-Apps & ApplicationSet switch, Argo Rollouts canary, Argo Workflows/Events, Helm |
| [ff-logistic-modulith](https://github.com/ffetih/ff-logistic-modulith) | Single-process Spring Modulith implementation (`ApplicationModules.verify()`, in-process + externalized outbox) |
| [ff-logistic-services](https://github.com/ffetih/ff-logistic-services) | Distributed implementation (warehousing, transportation, routing, nginx gateway) over HTTP and Kafka |
| [ff-logistic-shared](https://github.com/ffetih/ff-logistic-shared) / [ff-logistic-base](https://github.com/ffetih/ff-logistic-base) | Reusable domain cores, contracts, identity facade, analytics loader, reporting, and Spring Boot starter libraries |

Measured findings ([full comparison](https://ffetih.github.io/ff-logistic-docs/ff-logistic/comparison.html)):
- **Latency & footprint:** `12.7 ms` vs `20.1 ms` median cross-area latency (~37% lower) and `1,449 MiB` vs `2,413 MiB` idle RAM (~40% lower) on the modular monolith for the identical API surface.
- **Resilience & platform:** `0%` lost deliveries under a 60 s Kafka outage on both sides via transactional outbox; progressive canary rollouts, OpenTelemetry + Jaeger tracing, PostgreSQL `FORCE RLS`, Timefold route optimization, RustFS presigned S3 storage, and embedded Apache Superset BI.

---

## Certifications

<p align="left">
  <a href="https://www.credly.com/badges/03e8e392-c5cf-457f-a8d6-223877b503c8/public_url" target="_blank" rel="noopener noreferrer">
    <img src="https://images.credly.com/images/08096465-cbfc-4c3e-93e5-93c5aa61f23e/linkedin_thumb_image.png" width="84" alt="Google Cloud Associate Cloud Engineer" />
  </a>
  <a href="https://www.credly.com/badges/bebecf80-5a36-46d9-b813-a9218db3a6c1/public_url" target="_blank" rel="noopener noreferrer">
    <img src="https://images.credly.com/images/a366e439-0eee-419b-a6fd-48b7807c9035/linkedin_thumb_blob" width="84" alt="HashiCorp Certified: Vault Associate (003)" />
  </a>
  <a href="https://www.credly.com/badges/74a6acc9-87ed-4594-9657-b97495828a71/public_url" target="_blank" rel="noopener noreferrer">
    <img src="https://images.credly.com/images/6f614b71-3f2e-488e-8b29-71e90d4dbf80/linkedin_thumb_blob" width="84" alt="HashiCorp Certified: Terraform Associate (004)" />
  </a>
  <a href="https://www.credly.com/badges/ba527563-4239-4ee8-a81e-c0a385736587/public_url" target="_blank" rel="noopener noreferrer">
    <img src="https://images.credly.com/images/67dd8a95-8876-4051-9cb9-3d97c204f85a/linkedin_thumb_image.png" width="84" alt="KCSA: Kubernetes and Cloud Native Security Associate" />
  </a>
  <a href="https://www.credly.com/badges/0bd97d70-9a88-4992-8324-ef5649b5bbd7/public_url" target="_blank" rel="noopener noreferrer">
    <img src="https://images.credly.com/images/f28f1d88-428a-47f6-95b5-7da1dd6c1000/linkedin_thumb_KCNA_badge.png" width="84" alt="KCNA: Kubernetes and Cloud Native Associate" />
  </a>
</p>

| Certification | Issuer | Validity | Credential |
| --- | --- | --- | --- |
| Associate Cloud Engineer | Google Cloud | Jun 2026 – Jun 2029 | [Verify on Credly](https://www.credly.com/badges/03e8e392-c5cf-457f-a8d6-223877b503c8/public_url) |
| HashiCorp Certified: Vault Associate (003) | HashiCorp | May 2026 – May 2028 | [Verify on Credly](https://www.credly.com/badges/bebecf80-5a36-46d9-b813-a9218db3a6c1/public_url) |
| HashiCorp Certified: Terraform Associate (004) | HashiCorp | Apr 2026 – Apr 2028 | [Verify on Credly](https://www.credly.com/badges/74a6acc9-87ed-4594-9657-b97495828a71/public_url) |
| KCSA: Kubernetes and Cloud Native Security Associate | The Linux Foundation / CNCF | Jan 2026 – Jan 2028 | [Verify on Credly](https://www.credly.com/badges/ba527563-4239-4ee8-a81e-c0a385736587/public_url) |
| KCNA: Kubernetes and Cloud Native Associate | The Linux Foundation / CNCF | Jan 2026 – Jan 2028 | [Verify on Credly](https://www.credly.com/badges/0bd97d70-9a88-4992-8324-ef5649b5bbd7/public_url) |

---

## Core Stack

| Area | Technologies |
| --- | --- |
| Backend & Architecture | Java 25, Spring Boot, Spring Modulith, Spring Security, Hexagonal Architecture, DDD |
| Messaging & Data | Apache Kafka, PostgreSQL (Flyway, RLS), Hibernate, Timefold Solver, RustFS (S3) |
| Cloud, GitOps & Security | Kubernetes, Google Cloud, Argo CD, Argo Rollouts, Argo Workflows/Events, Helm, Terraform, HashiCorp Vault, Keycloak |
| Observability & Verification | OpenTelemetry, Jaeger, k6, JUnit 5, Testcontainers, Vitest, Playwright |
| Frontend & Documentation | TypeScript, React, Vite, Antora, AsciiDoc, Graphviz, PlantUML, Mermaid |
