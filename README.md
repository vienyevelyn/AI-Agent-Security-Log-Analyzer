# 🦞 AI-Powered Cyber Threat Detection Lab
### Autonomous Security Log Analysis using OpenClaw 2026

## 🎯 Overview
This project demonstrates the deployment of an autonomous AI Agent designed to monitor and analyze system logs for security breaches. By integrating the **OpenClaw v2026.5.7** agentic framework with **Google Gemini 1.5 Flash**, I created a pipeline that moves from raw log ingestion to actionable threat intelligence without manual intervention.

## 🛠️ The Tech Stack
* **Framework:** OpenClaw 2026.5.7 (Agentic CLI & Gateway)
* **Intelligence:** Google Gemini 1.5 Flash (via OpenAI-compatible bridge)
* **Environment:** VMware / Ubuntu 24.04 LTS
* **Language:** Bash, JSON5, Node.js

## 🛡️ Security Use Case: SSH Brute-Force Detection
I simulated a common attack vector: an SSH brute-force attempt leading to a successful root compromise.
* **Target File:** `~/suspicious_activity.log`
* **Agent Task:** Identify attacker source IPs, analyze the progression of the attack, and verify if the system was breached.

## 🚀 Key Engineering Challenges (Troubleshooting)
The 2026.5.7 version of OpenClaw introduced several strict validation schemas. I successfully resolved the following:
* **JSON5 Schema Validation:** Fixed `Zod` validation errors by strictly adhering to the new model-object structure (requiring specific `id` and `name` tags).
* **API Routing (404 Error):** Identified a routing bug in the native Google provider and implemented a workaround using the `openai-completions` API bridge via the Gemini `/v1beta/openai/` endpoint.
* **Service Orchestration:** Managed `systemd` user-services and resolved file-system locks (`gateway.lock`) during the deployment phase.

## 📊 Results
Upon execution, the AI Agent correctly identified:
1. **Attacker IP:** `192.168.1.105`
2. **Attack Pattern:** 3 failed login attempts followed by a successful `Accepted password` for the root user.
3. **Escalation:** Flagged an unauthorized attempt to access `/etc/shadow` immediately following the breach.

## 📁 Repository Structure
* `Sample `suspicious_activity.log` used for analysis.
* `/configs`: Sanitized `openclaw.json` configuration (API keys removed).
* `README.md`: Project documentation.

---
