# Amine — Pure-Rust Security & Cost Guardrails for AI Agents

**Deterministic LLM/n8n/MCP loop killers, Zero-Data-Retention (ZDR) failover proxies, and local execution firewalls built in pure safe Rust (`0` external crates, `#![forbid(unsafe_code)]`).**

[![Official Website](https://img.shields.io/badge/Website-Pulpo-10b981?style=for-the-badge)](https://feamine709-byte.github.io)
[![Free Open Source](https://img.shields.io/badge/Cicada-MIT_Open_Source-2563eb?style=for-the-badge&logo=github)](https://github.com/feamine709-byte/cicada)
[![20 Free n8n Templates](https://img.shields.io/badge/n8n_Templates-20_Free_MIT-f97316?style=for-the-badge)](https://github.com/feamine709-byte/cicada/tree/main/examples/n8n-templates)
[![Contact B2B](https://img.shields.io/badge/Email-feamine709%40gmail.com-334155?style=for-the-badge&logo=gmail)](mailto:feamine709@gmail.com)

---

## Flagship Products & Open-Source Ecosystem

| Project | License / Model | What It Solves | Footprint |
| :--- | :--- | :--- | :--- |
| **[Pulpo](https://feamine709-byte.github.io)** ([Docs](https://github.com/feamine709-byte/pulpo)) | Commercial (`$300` 30-Day Pilot -> `$2,400/yr`) | `<4ms` hit-3 mutating loop kill, anti-obfuscation, `429`/`5xx` & Boiling-Frog EMA failover (including Cloud-to-Local Ollama TCP), Zero-Key credential isolation, per-client `X-Shield-Channel` isolation, Zero-Prompt Disk Storage (GDPR/PDPA ZDR), `/status` FinOps telemetry, and offline `SHA-256` audit verification for **n8n, Make & MCP agencies**. | `~505–693 KB` (5 platforms: Linux/Win/macOS x64 & ARM64) · `0.89–1.14 MB` RAM · `0` crates |
| **[Cicada](https://github.com/feamine709-byte/cicada)** | **Free MIT Open Source** | Local execution firewall, universal MCP proxy (`--mcp-proxy`), dynamic tool pruner (`--prune-tools`), 3-strike loop breaker, `[REDACTED]` DLP secret scrubbing, and `--monitor` Flight Recorder for Claude Code, Cursor, Windsurf & Antigravity. | Single Rust binary · `0` external crates · `#![forbid(unsafe_code)]` |
| **[20 Free n8n Templates](https://github.com/feamine709-byte/cicada/tree/main/examples/n8n-templates)** | **Free MIT Open Source** | 20 ready-to-import production n8n workflows covering AI loop shields, multi-client WhatsApp/Telegram isolation, PII/DLP prompt gates, B2B lead scoring, invoice math checks, RAG chunking, GitHub PR review & uptime monitoring. | Standard built-in n8n nodes · Zero paid plugins |

---

## Live Binary Execution Proof

| Pulpo: Hit-3 Loop Kill & 503 Auto-Failover | Cicada (MIT): DLP Redaction, Layer 1 Block & Flight Recorder |
| :---: | :---: |
| ![Pulpo Live Demo](https://raw.githubusercontent.com/feamine709-byte/pulpo/main/assets/02-pulpo-live-n8n-loop-failover-demo.gif) | ![Cicada Live Demo](https://raw.githubusercontent.com/feamine709-byte/cicada/main/assets/01-cicada-live-security-demo.gif) |

---

## Two Clear Ways to Get Started

1. **Try Free Open Source Right Now (MIT):**  
   Install **Cicada** in one line (`cargo install --git https://github.com/feamine709-byte/cicada.git`) or import any of the **[20 Free Production n8n Templates](https://github.com/feamine709-byte/cicada/tree/main/examples/n8n-templates)**.
2. **Test Pulpo Safely on Live Agency Workflows (`--simulate` Shadow Mode):**  
   Run passive **Shadow / Simulate Mode (`--simulate`)** with **zero live requests blocked** inside the **`$300` 30-Day Production Pilot** (100% credited toward the **`$2,400/year`** annual production license, backed by a 14-day refund guarantee).

---

## Architecture Guides & Direct Contact

- **Side-by-Side Comparison:** [Pulpo vs LiteLLM, agentgateway & Bifrost](https://feamine709-byte.github.io/pulpo-vs-litellm.html)
- **Engineering Guides:** [Why n8n Wait Nodes Fail on Mutating AI Loops](https://feamine709-byte.github.io/n8n-loop-guardrail.html) · [Zero-Prompt-Storage LLM Proxy for GDPR/PDPA](https://feamine709-byte.github.io/zdr-llm-proxy-gdpr.html)
- **Direct B2B Inquiries & Pilots:** [feamine709@gmail.com](mailto:feamine709@gmail.com) · [https://feamine709-byte.github.io](https://feamine709-byte.github.io)
