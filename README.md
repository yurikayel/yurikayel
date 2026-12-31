# Yuri Kayel

Senior Android Engineer with 10 years shipping Kotlin and Java applications across banking (100M+ users), POS terminals, and reusable mobile SDKs.

São Paulo, Brazil (UTC-3) · English C2 · US/EU remote overlap

### Engineering focus

Fail-closed defaults, explicit module contracts, and honest trade-offs when the network drops, the vehicle moves, requests retry, or the server cannot be trusted.

### Selected Projects (Public Portfolio)

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| [finbridge-bff-kotlin](https://github.com/yurikayel/finbridge-bff-kotlin) | Spring Boot 3.4 · Kotlin 2.1 · WebFlux/Coroutines · DGS 10 GraphQL · gRPC · Kafka KRaft · Redis 7 · PG 16 · Apigee X · K8s | Reference banking BFF (`main=639b509`): Netflix DGS 10 GraphQL (`@DgsDataLoader("accounts")` + `CardsDataLoader` fixing `graphql-java 22.3` N+1 race + `supervisorScope` partial-failure isolation, `ADR-0001`), `grpc-kotlin`, Kafka KRaft + DLT (`PixDltConsumer`, `finbridge_pix_dlt_total`, Testcontainers E2E for `processing_error` + `malformed_payload`), SSE (`MutableSharedFlow`, LGPD-masked), fail-open Redis 7, PG 16/Flyway, OpenAPI `3.1.0` (4 routes, CI parity), `apigeelint` `0/0` *(static only; no managed GCP runtime)*, `k8s/` (`kubeconform` `7/7`), `observability/` (5 alerts / 5 Grafana panels / 5 metrics), CI **`43/43`** (`FinBridgeIntegrationTest` `4/4`, `skipped=0`) |
| [openpay-ledger](https://github.com/yurikayel/openpay-ledger) | Ktor 3 · KMP (Android · Desktop · WasmJs) · Angular Admin · PG 16 · Redis 7 · Outbox/DLQ · OIDC · K8s | Double-entry digital wallet (`master=62f890f`): PG 16 append-only ledger + double-entry zero-sum concurrent invariant test, Outbox/DLQ (bounded `limit`+`offset` pagination, `FOR UPDATE SKIP LOCKED`, HMAC-SHA256), fail-open Redis 7 cache, `TokenBucketRateLimiter` (`429` + `Retry-After`) + `:shared` `429` transient retry + `HomeViewModel` E2E `429` recovery, OIDC `RS256`/JWKS, OpenAPI `3.1.0` (17 routes, dual-auth, CI parity), `k8s/` (`kubeconform -strict`), `observability/` (8 alerts / 10 panels / `10/10` metrics), **`187` tests / `40` suites** (`126` backend + `31` shared + `30` admin) |
| [autodroid-calm-cockpit](https://github.com/yurikayel/autodroid-calm-cockpit) | AAOS · Kotlin 2.2 · Compose · M3 · Media3 · Room | Release **`v1.3.0`** (`main=c455e28`) — 4 modules (`:core:car` `6`, `:core:domain` `27` incl. pure-JVM `VoiceCommandParser` + 4 parser bugs fixed, `:core:designsystem` `1`, `:app` `356`), **`390/390`** unit tests, DS lint `0`, `:app` lint `0` errors (`9` unfiltered dep notices, baseline `48→37`), `DrivingUxRestrictionContractTest` (`9/9`, 3 AAOS driving UX safety bugs fixed), `RadioPlaybackService` `!controller.isTrusted` guard, R8 release check green |
| [job-radar-hitl](https://github.com/yurikayel/job-radar-hitl) | Python · Local-First HITL · Hybrid RAG · Evals | Applied AI job radar (`main=c19c4e0`, `zero auto-apply`): Hybrid RAG (`BM25 + Dense TF-IDF + RRF`), `110` fact-audit (`F1=1.0`, `FPR=0%`), `18`-case PT↔EN ablation (`v2.3.0`), `23/23` red-team, **`50/50` mutants killed**, `diff_evals.py` + `validate_spans` / `job-radar trace --check` CI gate, `EVAL_ONCALL_RUNBOOK.md`, **`93` tests** |
| [vox](https://github.com/yurikayel/vox) | Local-First PWA (`AGPL-3.0`) · E2EE v2 · Rust `no_std` · Python | Release **`v7.185-mvp-alpha`** (`main=5c25d7ef`: **`8,541` tests** = `8,085` JS + `456` Py) · `develop=2ded39f6` (`3/30`): **`244` static boot mods** (`−84` vs `328`), **`656,245 B` gz**, depth `5`, **`10.68 s`** Slow 3G model, **`8,095` JS** (`8,091 pass / 0 fail / 4 skip`) + **`456` Py**, `0` CodeQL alerts |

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
