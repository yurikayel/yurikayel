# Yuri Kayel

Senior Android Engineer with 10 years shipping Kotlin and Java applications across banking (100M+ users), POS terminals, and reusable mobile SDKs.

São Paulo, Brazil (UTC-3) · English C2 · US/EU remote overlap

### Engineering focus

Fail-closed defaults, explicit module contracts, and honest trade-offs when the network drops, the vehicle moves, requests retry, or the server cannot be trusted.

### Selected Projects (Public Portfolio)

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| [finbridge-bff-kotlin](https://github.com/yurikayel/finbridge-bff-kotlin) | Spring Boot 3.4 · Kotlin 2.1 · WebFlux/Coroutines · DGS 10 GraphQL · gRPC · Kafka KRaft · Redis 7 · PG 16 · Apigee X · K8s | Reference banking BFF (`main=7c4de83`): Netflix DGS 10 GraphQL (`@DgsDataLoader("accounts")` + `CardsDataLoader` fixing `graphql-java 22.3` N+1 race + `supervisorScope` isolation `ADR-0001` + `MaxQueryDepthInstrumentation(8)` / `MaxQueryComplexityInstrumentation(100)` DoS guards), `grpc-kotlin` (end-to-end `X-Correlation-Id` HTTP→`ReactorContext`→Coroutines→gRPC `CorrelationIdServerInterceptor`), Kafka KRaft + DLT (`PixDltConsumer`, Testcontainers E2E for `processing_error` + `malformed_payload`), SSE, bounded LRU `RateLimitWebFilter` (`429` RFC 7807), fail-open Redis 7, PG 16/Flyway, OpenAPI `3.1.0` (`4` routes w/ `429`), `apigeelint` `0/0` *(static only; no managed GCP runtime)*, `k8s/` (`kubeconform` `7/7`), `observability/` (`6` alerts / `6` panels / `6` metrics), CI **`57/57`** (`FinBridgeIntegrationTest` `4/4`, `skipped=0`) |
| [openpay-ledger](https://github.com/yurikayel/openpay-ledger) | Ktor 3 · KMP (Android · Desktop · WasmJs) · Angular Admin · PG 16 · Redis 7 · Outbox/DLQ · OIDC · K8s | Double-entry digital wallet (`master=7ba99d3`): Angular Admin (Outbox `Previous`/`Next` pagination, refreshed 2× Retina PNG), PG 16 + zero-sum concurrent invariant, Outbox/DLQ (`limit`+`offset`), `IdempotencySpec`/refund `reason` mismatch `409 Conflict`, fail-open Redis 7, `TokenBucketRateLimiter` (`429` + `Retry-After`) + `:shared` `429` retry + `HomeViewModel` E2E `429` recovery, OIDC `RS256`/JWKS, OpenAPI `3.1.0` (`17` routes, dual-auth, CI parity), `k8s/` (`kubeconform -strict`), `observability/` (`8` alerts / `10` panels / `10/10` metrics), **`193` tests / `40` suites** (`130` backend + `31` shared + `32` admin) |
| [autodroid-calm-cockpit](https://github.com/yurikayel/autodroid-calm-cockpit) | AAOS · Kotlin 2.2 · Compose · M3 · Media3 · Room | Release **`v1.3.0`** (`main=545473e`) — 4 modules (`:core:car` `6`, `:core:domain` `27` incl. pure-JVM `VoiceCommandParser`, `:core:designsystem` `15` WCAG AA / `CarDimens` / typography contracts, `:app` `364` incl. `RetrofitFactory` HTTPS-only guard + `DrivingUxRestrictionContractTest` + `RadioPlaybackService` `!isTrusted`), **`412/412`** unit tests, DS lint **`0`**, `:app` lint **`0` errors** (`9` unfiltered dep notices, baseline **`48→37`**), R8 release check green |
| [job-radar-hitl](https://github.com/yurikayel/job-radar-hitl) | Python · Local-First HITL · Hybrid RAG · Evals | Applied AI job radar (`main=b039df0`, `zero auto-apply`): Hybrid RAG (`BM25 + Dense TF-IDF + RRF`), **`110`** fact-audit (`F1=1.0`, `FPR=0%`), **`18`-case PT↔EN ablation** (`v2.3.0`), **`23/23`** red-team, **`54/54` mutants killed**, `httpx.MockTransport` DI contracts for all 4 cloud LLM/embedding adapters (`redact_secrets`), `diff_evals.py` + `validate_spans` / `trace --check` CI gate, `EVAL_ONCALL_RUNBOOK.md`, **`121` tests / `16` modules** |
| [vox](https://github.com/yurikayel/vox) | Local-First PWA (`AGPL-3.0`) · E2EE v2 · Rust `no_std` · Python | Release **`v7.185-mvp-alpha`** (`main=5c25d7ef`: **`8,541` tests** = `8,085` JS + `456` Py) · `develop=35d54f1d` **`6/30`**: **`236` static boot mods** (`−92` vs `328`, **`−133` vs `369`**), **`632,127 B` gz**, depth **`5`**, **`10.42 s`** Slow 3G model, **`8,107` JS** (`8,103 pass / 0 fail / 4 skip`) + **`456` Py**, `0` CodeQL alerts |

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
