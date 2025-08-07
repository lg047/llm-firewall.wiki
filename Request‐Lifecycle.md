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
