# Yuri Kayel

Senior Android Engineer with 10 years shipping Kotlin and Java applications across banking (100M+ users), POS terminals, and reusable mobile SDKs.

São Paulo, Brazil (UTC-3) · English C2 · US/EU remote overlap

### Engineering focus

Fail-closed defaults, explicit module contracts, and honest trade-offs when the network drops, the vehicle moves, requests retry, or the server cannot be trusted.

### Selected Projects

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| [autodroid-calm-cockpit](https://github.com/yurikayel/autodroid-calm-cockpit) | AAOS · Kotlin 2.2 · Compose · M3 · Media3 · Room | 4 modules (`:app` → `:core:domain` → `:core:car`, `:core:designsystem`), `Float.isFinite()` fail-closed, WCAG 2.1 AA (6 schemes), AAOS a11y/touch-target contract tests, `RadioPlaybackService` `!controller.isTrusted` security guard & manifest contract tests, `cleartextTrafficPermitted="false"`, `values-night` + monochrome icon, `ADR-0006`, `ONCALL_AND_DESIGN_DECISIONS.md`, `:core:designsystem:lintDebug` 0 issues, `:app:lintDebug` 0 errors (baseline `48 → 37`, 9 unfiltered dep notices), 372/372 unit tests (`6` `:core:car` + `14` `:core:domain` + `1` `:core:designsystem` + `351` `:app`), R8 `assembleRelease` CI |
| [openpay-ledger](https://github.com/yurikayel/openpay-ledger) | KMP (Android · Desktop · WasmJs) · Ktor · PostgreSQL 16 · Redis 7 · Room · Angular | 3 KMP targets incl. `:webApp` (`roomMain`), Flyway `V1`–`V3` PG 16, append-only double-entry + compensating refunds, BFF parallel Coroutines (`withTimeout` + `CircuitBreaker` + `InMemoryTtlCache` / fail-open Redis 7 Lettuce cache), `TokenBucketRateLimiter` (`429` + `Retry-After` + `openpay_rate_limit_rejected_total`), `:shared` HTTP `429` transient retry preserving `idempotencyKey`, `API_KEY_OR_JWT` (HS256 + OIDC `RS256`/JWKS, pure-JDK), `/health/live` & `/health/ready`, 7 `k8s/` manifests (`kubeconform -strict` CI), LGPD docs, `X-Request-Id`, `ONCALL_PLAYBOOK.md`, Admin UI screenshots, 17 contract-checked routes, 183 tests / 40 suites (`124` backend / `24` suites JUnit 5 + MockK + Testcontainers + `29` shared / `4` suites + `30` admin / `12` suites) |
| [vox](https://github.com/yurikayel/vox) | Local-First PWA (`AGPL-3.0`) · E2EE v2 · Rust · Python | `no_std` zero-unsafe Rust core, AAD crypto-agility, Slow 3G boot budgets on `develop` (253 static modules, `674,076 B` gz / <659 KiB binary, depth 5, `10.87 s` / `10,871 ms` model; `8,081` JS [`8,077` pass / `0` fail / `4` skipped] + `456` Python relay tests [`OK, skipped=1`]; `main` `v7.184-mvp-alpha`: `8,009` JS + `456` Python = `8,465` tests), AST complexity/hardening gates, 0 open CodeQL alerts |

### Core Stack

- **Mobile & Automotive:** Kotlin, Java, Jetpack Compose, Material 3, Android Automotive OS (AAOS), Media3, Hilt, Room, Dart / Flutter
- **Multiplatform & Backend:** Kotlin Multiplatform (KMP), Ktor, PostgreSQL, Redis (portfolio), Flyway, Double-Entry Ledgers, Angular, REST / OpenAPI, Kubernetes manifests (portfolio)
- **Systems & Quality:** Rust, WebAssembly, Offline-first / Local-first architecture, E2EE, Clean Architecture, Automated Testing & CI
- **Applied AI & Evals:** Hybrid RAG (BM25 + Vector + RRF), deterministic grounding & anti-hallucination evals, mutation testing, prompt-injection red-teaming

### Track Record

- **Banking at scale:** Itaú (100M+), Santander (100M+), and Santander Empresas (5M+)
- **Consumer & sports:** Golden State Warriors (1M+)
- **Open source:** 4 Dart/Flutter packages on `pub.dev`
- **Teaching:** Clean Architecture and testing to 30+ developers (Digital House)
