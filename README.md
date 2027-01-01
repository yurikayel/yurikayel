# Yuri Kayel

Senior Android Engineer with 10 years shipping Kotlin and Java apps across banking (100M+ users), POS terminals, and reusable mobile SDKs.

São Paulo, Brazil (UTC-3) · English C2 · US/EU remote overlap · [Live Bilingual Resume](https://yurikayel.github.io/yuri_xp/)

### Engineering focus

Fail-closed defaults, explicit module contracts, and honest trade-offs when the network drops, the vehicle moves, requests retry, or the server cannot be trusted.

### Selected Projects (Public Portfolio)

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| [finbridge-bff-kotlin](https://github.com/yurikayel/finbridge-bff-kotlin) | Spring Boot 3.4 · Kotlin 2.1 · DGS GraphQL · gRPC · Kafka · Apigee X · K8s | Multi-protocol reference banking BFF with GraphQL N+1/DoS guards, end-to-end gRPC correlation IDs, Kafka DLT, bounded rate limiting, fail-open Redis, and Apigee X default-deny routing *(static validation)*. **57/57** CI checks green · **CodeQL** green. |
| [openpay-ledger](https://github.com/yurikayel/openpay-ledger) | Ktor 3 · KMP (Android · Desktop · WasmJs) · Angular · PG 16 · Redis 7 · OIDC | Double-entry digital wallet with append-only ledger invariants, Outbox/DLQ pagination, idempotent refund `409` handling, `429` retry recovery, and OIDC `RS256`/JWKS auth. **195 tests / 41 suites**, **17** OpenAPI routes, **0** prod hardening violations · **CodeQL** green. |
| [autodroid-calm-cockpit](https://github.com/yurikayel/autodroid-calm-cockpit) | AAOS · Kotlin 2.2 · Compose · M3 · Media3 · Room | Release **v1.3.1** — 4-module Android Automotive cockpit with WCAG AA design-system contracts, pure-JVM voice parsing, HTTPS-only guards, and driving UX restrictions. **412/412** tests, **0** DS lint / **0** `:app` lint errors (baseline `37`), R8 green · **CodeQL** green. |
| [job-radar-hitl](https://github.com/yurikayel/job-radar-hitl) | Python · Local-First HITL · Hybrid RAG · Evals | Local-first Applied AI job radar with zero auto-apply, Hybrid RAG (`BM25 + Dense TF-IDF + RRF`), grounding/anti-hallucination evals, and prompt-injection red-teaming. **122 tests / 16 modules**, **54/54** mutants killed · **CodeQL** green. |
| [vox](https://github.com/yurikayel/vox) | Local-First PWA (`AGPL-3.0`) · E2EE v2 · Rust `no_std` · Python | Offline-first encrypted messenger (**v7.185-mvp-alpha**, **8,541** tests on `main`). On `develop`: **236** static boot modules, **10.42 s** Slow 3G model, 2 nightly E2E bugs fixed · **CodeQL** `0` open. |

### Core Stack

- **Mobile (production):** Kotlin, Java, Jetpack Compose, Material 3, Hilt, Room, Dart / Flutter, Swift (iOS) · *Portfolio:* Android Automotive OS (AAOS), Media3
- **Backend & Platform (production + portfolio):** Production REST/BFF contract design, Node.js (Heroku), SQL, Docker, CI/CD, GCP · *Portfolio only (not prior employer production):* Spring Boot 3.4, Ktor 3, Kafka KRaft, DGS GraphQL, gRPC, Redis 7, PostgreSQL 16/Flyway, OIDC `RS256`/JWKS, Apigee X (static validation), Kubernetes manifests, Testcontainers
- **Systems & Quality:** Rust (`no_std`), WebAssembly, Offline-first / Local-first architecture, E2EE v2, Clean Architecture, Automated Testing & CI, AST hardening gates
- **Applied AI & Evals (portfolio):** Hybrid RAG (`BM25 + Dense TF-IDF + RRF`), deterministic grounding & anti-hallucination evals, mutation testing, prompt-injection red-teaming

### Track Record

- **Banking at scale:** Itaú (100M+), Santander (100M+), and Santander Empresas (5M+)
- **Consumer & sports:** Golden State Warriors (1M+)
- **Open source:** 4 Dart/Flutter packages on `pub.dev`
- **Teaching:** Clean Architecture and testing to 30+ developers (Digital House)
