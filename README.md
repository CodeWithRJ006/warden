# Warden

[![CI](https://github.com/CodeWithRJ006/warden/actions/workflows/ci.yml/badge.svg)](https://github.com/CodeWithRJ006/warden/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A security gateway prototype in Go that mediates interactions between AI agents and financial tools.

### What It Is & Why It Exists
**Core Principle:** *The AI can propose an action; it cannot grant itself authority to execute it.*

LLMs are non-deterministic and vulnerable to prompt injection, hallucination, and role spoofing. Warden establishes a deterministic trust boundary, ensuring financial actions (e.g., refunds, settlements) execute strictly within role, threshold, and data privacy limits.

### Architecture & Trust Boundary

```mermaid
flowchart LR
    A[Untrusted AI Agents] --> B[Warden Gateway: Rate Limit & Actor]
    B --> C[Presidio PII Scan & PG Vault]
    C --> D[Deterministic Go Policy Engine]
    D -->|Allow| E[Local/Clean Model or Financial Tool]
    D -->|Deny / Fail-Closed| F[403 / 503 + Audit Log]
```
1. **Identity & Rate Limiting:** Enforces caller identity (`X-Warden-Actor`) and distributed sliding-window rate limits via **Redis**.
2. **PII/PAN Tokenization:** Scans payloads via **Microsoft Presidio** and stores sensitive entities in a **PostgreSQL** vault as reversible tokens (`[CARD_001]`).
3. **Model Routing (Fail-Closed):** Sensitive payloads route strictly to local models; external fallback is allowed *only* for clean data. If local models fail on sensitive data, Warden **fails closed** (503).
4. **Deterministic Policy Engine:** Pure-Go engine evaluates actions against strict role and amount bounds (e.g., `finance-operator` $\le$ ₹10k; unauthorized roles denied).
5. **Structured Audit Trail:** Persists queryable, structured JSON decision traces to **PostgreSQL**.

### Stack
Go, Redis, PostgreSQL, Microsoft Presidio, Docker Compose.

### Quickstart

```bash
git clone https://github.com/CodeWithRJ006/warden.git && cd warden

# Run Go unit tests (no external services required)
go test ./...

# Start full stack (Go gateway, Redis, PostgreSQL, Presidio)
docker compose up --build -d
```

### Project Status

- **Works:** Pure-Go policy engine, PII tokenization helpers, model routing, and server unit tests (`go test ./...` across `model`, `pii`, `policy`, `server`).
- **Prototype:** Full runtime gateway requires Docker Compose (Redis, PostgreSQL, Presidio).
- **Next:** Complete reverse detokenization before tool execution and wire `Idempotency-Key` enforcement.

### Known Gaps (Prototype vs. Production)
- **Upstream Identity:** Simulates identity via `X-Warden-Actor` header; production requires upstream OIDC/mTLS verification.
- **Reverse Detokenization:** Ingress tokenizes into vault; token-to-raw resolution before tool execution is in progress.
- **Idempotency:** Distributed rate limiting is live; `Idempotency-Key` interface is designed but pending runtime wiring.

### Design Decisions & Threat Model
The repository documents a scoped **Threat Model** (injection, PII leaks, failure modes) and **8 Architecture Decision Records**:
- **ADR-001/007:** Deterministic policy & fail-closed defaults over probabilistic LLMs.
- **ADR-002:** Reversible vault tokenization over destructive redaction.
- **ADR-003:** Sensitive routing strictly isolated to local models.
- **ADR-004/005:** Redis for distributed rate limits; PostgreSQL for audit/vault.
- **ADR-006:** Synchronous HTTP architecture (no Kafka overhead).
- **ADR-008:** Trusted upstream identity injection over untrusted payload fields.

### License

[MIT](LICENSE)

---

*Built with AI coding assistance (Google Antigravity); design and verification by me.*
