<p align="center">
  <img src="https://raw.githubusercontent.com/Kiberlabs/kiberlabs.github.io/main/assets/kiberlabs_logo_oficial.jpg" alt="KiberLabs Official Logo" width="140" />
</p>

<h1 align="center">KiberLabs — AI & Python B2B Automation Studio</h1>

<p align="center">
  <strong>Deterministic Python 3.11+ Systems · Zero-Token Sieves · 24/7 Omnichannel Bots · Grounded RAG · Invoice Reconciliation · FastAPI + Docker</strong><br/>
  Senior-reviewed fixed-price engineering delivered in 2–7 days.<br/><br/>
  <a href="https://kiberlabs.github.io"><strong>🌐 Live Sandbox</strong></a> ·
  <a href="https://kiberlabs.github.io/benchmarks.html"><strong>⚡ Benchmarks & Red-Team</strong></a> ·
  <a href="https://kiberlabs.github.io/trust.html"><strong>🛡️ Trust Center & ADRs</strong></a> ·
  <a href="https://kiberlabs.github.io/sow.html"><strong>📄 SOW PDF Generator</strong></a>
</p>

---

## Core Open-Source Reference Engines & Verification Harness

| # | Repository | Domain & Capabilities | CI Status |
| :-: | :--- | :--- | :-: |
| **01** | **[`ecommerce-price-monitor-sieve`](https://github.com/Kiberlabs/ecommerce-price-monitor-sieve)** | Deterministic 3-stage Decimal net-margin sieve, offline SSRF URL guard, Tukey IQR outlier filter, price-drop alerts & SQLite WAL | [![CI](https://github.com/Kiberlabs/ecommerce-price-monitor-sieve/actions/workflows/ci.yml/badge.svg)](https://github.com/Kiberlabs/ecommerce-price-monitor-sieve/actions/workflows/ci.yml) |
| **02** | **[`omnichannel-lead-bot`](https://github.com/Kiberlabs/omnichannel-lead-bot)** | 24/7 WhatsApp/Telegram/Web lead qualification state machine, ES/EN zero-token NLU, GDPR opt-out silence & atomic SQLite WAL deduplication | [![CI](https://github.com/Kiberlabs/omnichannel-lead-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/Kiberlabs/omnichannel-lead-bot/actions/workflows/ci.yml) |
| **03** | **[`ai-shortform-video-pipeline`](https://github.com/Kiberlabs/ai-shortform-video-pipeline)** | Pre-flight 9:16 safe-zone QA gate, atomic `.ass` subtitle compiler, single-pass FFmpeg command-plan builder (no direct MP4 render or 2-pass EBU R128) & SQLite WAL QA ledger | [![CI](https://github.com/Kiberlabs/ai-shortform-video-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/Kiberlabs/ai-shortform-video-pipeline/actions/workflows/ci.yml) |
| **04** | **[`b2b-rag-citation-engine`](https://github.com/Kiberlabs/b2b-rag-citation-engine)** | Deterministic lexical retrieval (no LLM / no dense embeddings): article-aware legal/policy chunker, SQLite WAL + FTS5 BM25 bilingual search & zero-hallucination citation verifier | [![CI](https://github.com/Kiberlabs/b2b-rag-citation-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Kiberlabs/b2b-rag-citation-engine/actions/workflows/ci.yml) |
| **05** | **[`kiberlabs-automation-api`](https://github.com/Kiberlabs/kiberlabs-automation-api)** | Production FastAPI + multi-stage non-root Docker gateway with Constant-Time Static `X-API-Key` auth (`hmac.compare_digest`), in-process sliding-window rate limiting, 1 MB streaming body cap & SQLite WAL audit | [![CI](https://github.com/Kiberlabs/kiberlabs-automation-api/actions/workflows/ci.yml/badge.svg)](https://github.com/Kiberlabs/kiberlabs-automation-api/actions/workflows/ci.yml) |
| **06** | **[`b2b-invoice-reconciliation-engine`](https://github.com/Kiberlabs/b2b-invoice-reconciliation-engine)** | Multi-format invoice parser (JSON, UBL/Facturae XML, OCR), 3-way PO/GRN reconciliation with 0-100 risk score, IBAN MOD-97 & SHA-256 hash-chained SQLite ledger with dark-mode dashboard | [![CI](https://github.com/Kiberlabs/b2b-invoice-reconciliation-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/Kiberlabs/b2b-invoice-reconciliation-engine/actions/workflows/ci.yml) |
| **07** | **[`kiberlabs-benchmarks`](https://github.com/Kiberlabs/kiberlabs-benchmarks)** | Reproducible throughput & p50/p95/p99 latency harness (in-process auth + rate-limit core and durable per-message WAL dedup), 50-thread SQLite WAL contention stress test (0 `SQLITE_BUSY` crashes) & 165-payload Adversarial Red-Team security suite (0 runtime deps, weekly CI) | [![CI](https://github.com/Kiberlabs/kiberlabs-benchmarks/actions/workflows/ci.yml/badge.svg)](https://github.com/Kiberlabs/kiberlabs-benchmarks/actions/workflows/ci.yml) |
| **08** | **[`telegram-maintenance-rag-bot`](https://github.com/Kiberlabs/telegram-maintenance-rag-bot)** | Zero-dependency industrial maintenance intake & extractive FTS5 BM25 manual bot (no LLM) with atomic Telegram `update_id` dedup, EN/ES fault extraction, SQLite WAL+FTS5 & `[manual_id#section]` citations | [![CI](https://github.com/Kiberlabs/telegram-maintenance-rag-bot/actions/workflows/ci.yml/badge.svg)](https://github.com/Kiberlabs/telegram-maintenance-rag-bot/actions/workflows/ci.yml) |
| **09** | **[`rag-eval-hallucination-gate`](https://github.com/Kiberlabs/rag-eval-hallucination-gate)** | Deterministic zero-token RAG evaluation harness & inline `[doc_id#section]` hallucination gate with SQLite WAL+FTS5, numerical/normative/polarity checks & formula-safe scorecards | [![CI](https://github.com/Kiberlabs/rag-eval-hallucination-gate/actions/workflows/ci.yml/badge.svg)](https://github.com/Kiberlabs/rag-eval-hallucination-gate/actions/workflows/ci.yml) |
| **10** | **[`mcp-deterministic-gates`](https://github.com/Kiberlabs/mcp-deterministic-gates)** | Zero-dependency Python 3.11+ MCP HTTPS stdio bridge & typed SDK exposing all 5 hosted KiberLabs Apify verification gates with pinned-IP SSRF guard, Bearer-only auth & explicit offline demo mode | [![CI](https://github.com/Kiberlabs/mcp-deterministic-gates/actions/workflows/ci.yml/badge.svg)](https://github.com/Kiberlabs/mcp-deterministic-gates/actions/workflows/ci.yml) |

---

## Engineering Standards Included in Every Delivery

- **Typed Python 3.11+ & Pydantic v2:** Strict boundary validation (SSRF, path traversal, FTS5/SQL injection, webhook replay prevention, and Constant-Time Static `X-API-Key` auth via `hmac.compare_digest`).
- **Concurrent Persistence (`SQLite WAL` / PostgreSQL):** Configured with `PRAGMA journal_mode=WAL` and `busy_timeout=5000`, empirically verified in a 50-thread SQLite WAL contention stress test with `0` `SQLITE_BUSY` crashes under heavy writer serialization.
- **Automated Verification (`953+` pytest tests across 10 MIT repos + `165/165` Red-Team):** Every deliverable ships with reproducible tests across Python 3.11 and 3.12 in GitHub Actions CI, plus 165 adversarial Red-Team security payloads blocked with `0` bypasses.
- **100% Client IP Ownership & GDPR-Ready Isolation:** Zero-AI-training commitment, Senior Tech Lead QA sign-off, and clean operator handoff ([Read Trust Center & Public ADRs](https://kiberlabs.github.io/trust.html)).

---

<p align="center">
  <a href="https://kiberlabs.github.io">Live Sandbox</a> ·
  <a href="https://kiberlabs.github.io/benchmarks.html">Verified Benchmarks</a> ·
  <a href="https://kiberlabs.github.io/trust.html">Trust &amp; Security</a> ·
  <a href="https://kiberlabs.github.io/sow.html">Generate Fixed-Price SOW PDF</a>
</p>
