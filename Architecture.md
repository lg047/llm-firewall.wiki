# Architecture

```text
Your App ─▶ Proxy Core ─▶ OpenAI / Grok / local Llama
            │
            ├─ Evaluators  (PII, toxicity, jailbreak, copyright)
            ├─ Policy      (YAML → block / redact / allow)
            ├─ Metrics     (Prometheus + WebSocket)
            ├─ Evidence    (SHA-256 hash → S3)
            └─ Dashboard   (React gauges)

Proxy Core = FastAPI + httpx async stream.
Evaluators reuse regex, spaCy/Detoxify, Rebuff, Grok SDK.
Policy file lives in policy/default.yml; hot-reload every 30 s.
Evidence Vault stores tamper-proof JSON in an S3 bucket set to WORM.

See Request-Lifecycle for the 8-step flow.

---