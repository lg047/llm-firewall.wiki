# Architecture

```text
Your App ─▶ Proxy Core ─▶ OpenAI / Grok / local Llama
            │
            ├─ Evaluators  (PII, toxicity, jailbreak, copyright)
            ├─ Policy      (YAML → block / redact / allow)
            ├─ Metrics     (Prometheus + WebSocket)
            ├─ Evidence    (SHA-256 hash → S3)
            └─ Dashboard   (React gauges)
