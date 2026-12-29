# Yuri Kayel

Senior Android Engineer with 10 years shipping Kotlin and Java applications across banking (100M+ users), POS terminals, and reusable mobile SDKs.

São Paulo, Brazil (UTC-3) · English C2 · US/EU remote overlap

### Engineering focus

Fail-closed defaults, explicit module contracts, and honest trade-offs when the network drops, the vehicle moves, requests retry, or the server cannot be trusted.

### Selected Projects

| Project | Stack | Highlights |
| :--- | :--- | :--- |
| [autodroid-calm-cockpit](https://github.com/yurikayel/autodroid-calm-cockpit) | AAOS · Kotlin 2.2 · Compose · M3 · Media3 · Room | 4-module architecture (`:app` → `:core:domain` → `:core:car`, `:core:designsystem`), pure-JVM safety & domain modules (`Float.isFinite()` fail-closed), WCAG 2.1 AA (6 brand × day/night schemes), `cleartextTrafficPermitted="false"`, `values-night` + monochrome icon, 344/344 tests, R8 `assembleRelease` CI |
| [openpay-ledger](https://github.com/yurikayel/openpay-ledger) | KMP (Android · Desktop · WasmJs) · Ktor · PostgreSQL 16 · Room · Angular | 3 KMP targets compiling in CI (Room isolated in `roomMain`), Flyway `V1`–`V3`, append-only double-entry ledger + `prevent_ledger_mutation()` triggers, idempotent compensating refunds, `OfflinePaymentQueue` + DLQ recovery (`MIGRATION_1_2` SQLite test), `AdminAuth` + `X-Request-Id` + HMAC webhooks, 14 contract-checked routes, 123 tests |
| [vox](https://github.com/yurikayel/vox) | Local-First PWA (`AGPL-3.0`) · E2EE v2 · Rust · Python | `no_std` zero-unsafe Rust core, AAD crypto-agility, Slow 3G boot budgets (271 static modules, depth 5, 11.3 s model on `develop`), AST complexity/hardening gates, 0 open CodeQL alerts, 8,060 JS + 456 Python relay tests |

### Core Stack

- **Mobile & Automotive:** Kotlin, Java, Jetpack Compose, Material 3, Android Automotive OS (AAOS), Media3, Hilt, Room, Dart / Flutter
- **Multiplatform & Backend:** Kotlin Multiplatform (KMP), Ktor, PostgreSQL, Flyway, Double-Entry Ledgers, Angular, REST / OpenAPI
- **Systems & Quality:** Rust, WebAssembly, Offline-first / Local-first architecture, E2EE, Clean Architecture, Automated Testing & CI
- **Applied AI & Evals:** Hybrid RAG (BM25 + Vector + RRF), deterministic grounding & anti-hallucination evals, mutation testing, prompt-injection red-teaming

### Track Record

- **Banking at scale:** Itaú (100M+), Santander (100M+), and Santander Empresas (5M+)
- **Consumer & sports:** Golden State Warriors (1M+)
- **Open source:** 4 Dart/Flutter packages on `pub.dev`
- **Teaching:** Clean Architecture and testing to 30+ developers (Digital House)
