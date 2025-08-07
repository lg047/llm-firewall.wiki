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

## 3  Request-Lifecycle.md

```markdown
# Request Lifecycle

1. Prompt arrives at `/v1/chat/completions`.
2. Quick scans (regex, toxicity, jailbreak).
3. Policy decides -- pass • redact • block.
4. Safe prompt streams to upstream model.
5. Response chunks scanned + redacted inline.
6. Clean text streams back to caller.
7. Prompt & reply hashed; JSON → S3.
8. Counters (+1 blocked, +1 passed…) push to dashboard.
