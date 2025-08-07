```markdown
# Compliance Mapping

| Regulation | Proxy Feature | How it helps |
|------------|---------------|--------------|
| GDPR Art 5 (data minimisation) | PII mask before prompt leaves proxy | No personal data processed by upstream model. |
| GDPR Art 30 (records) | SHA-256 log in S3 | Immutable, time-stamped record for audits. |
| EU AI-Act Post-Market | Continuous monitors + violations dashboard | Ongoing risk management evidence. |
| SOC-2 CC6 | Bandit, mypy, CI logs | Demonstrates secure SDLC and monitoring. |
