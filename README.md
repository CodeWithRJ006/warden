# Warden

A security gateway in Go that mediates interactions between AI agents and financial tools.

### What It Is & Why It Exists
**Core Principle:** *The AI can propose an action; it cannot grant itself authority to execute it.*

LLMs are non-deterministic and vulnerable to prompt injection, hallucination, and role spoofing. Warden establishes a deterministic trust boundary, ensuring financial actions (e.g., refunds, settlements) execute strictly within role, threshold, and data privacy limits.

### Architecture & Trust Boundary
```
Untrusted (AI Agents) ──▶ [ Warden Gateway ] ──▶ Trusted Financial APIs
```
1. **Identity & Rate Limiting:** Enforces caller identity (`X-Warden-Actor`) and distributed sliding-window rate limits via **Redis**.
2. **PII/PAN Tokenization:** Scans payloads via **Microsoft Presidio** and stores sensitive entities in a **PostgreSQL** vault as reversible tokens (`[CARD_001]`).
3. **Model Routing (Fail-Closed):** Sensitive payloads route strictly to local models; external fallback is allowed *only* for clean data. If local models fail on sensitive data, Warden **fails closed** (503).
4. **Deterministic Policy Engine:** Pure-Go engine evaluates actions against strict role and amount bounds (e.g., `finance-operator` $\le$ ₹10k; unauthorized roles denied).
5. **Structured Audit Trail:** Persists queryable, structured JSON decision traces to **PostgreSQL**.

### Stack
Go, Redis, PostgreSQL, Microsoft Presidio, Docker Compose.

### Quickstart (Docker Compose)
```bash
git clone https://github.com/CodeWithRJ006/warden.git && cd warden
docker compose up --build -d

# Run automated end-to-end tests
powershell -File .\run_e2e_tests.ps1

# (Optional) Decision Trace UI
cd ui && npm install && npm run dev
```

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
