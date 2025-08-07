# LLM Safety-Proxy

A drop-in reverse-proxy that:

* **Filters** prompts & responses for PII, toxicity, jailbreaks, copyright.
* **Masks or blocks** risky content in real time (< 150 ms overhead).
* **Stores** SHA-256-hashed logs in S3 (WORM) for GDPR / EU-AI-Act audits.
* **Shows** live metrics in a React dashboard.

Target users → EU/UK SMEs that embed ChatGPT-style features but lack an AI-safety team.  
Price target → £150–300 / month tier (~50 k requests).

▸ See **Roadmap** for build timeline.  
▸ See **Architecture** for data flow.  
▸ See **Dev Guide** to start coding.
