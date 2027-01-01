![Awesome AI Access Security Banner](assets/banner.svg)

# Awesome AI Access Security

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## Top AI Access Security, GenAI DLP & LLM Guardrail Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Shadow AI Discovery, GenAI Data Loss Prevention (DLP), Prompt Injection Guardrails, AI Gateway Governance & PII Redaction*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **AI Access Security** and **LLM Governance**. These tools monitor, govern, and secure employee and application interactions with Large Language Models (LLMs), AI agents, and SaaS GenAI tools—preventing sensitive data leakage, detecting shadow AI usage, blocking prompt injections, and enforcing zero-trust AI access policies.



**Examples** include Palo Alto Networks AI Access Security, Zscaler AI Data Protection, Netskope, Nightfall AI, Harmonic Security, Lasso Security, WitnessAI, Aim Security, Apex Security, and CalypsoAI (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, input/output LLM guardrails, automated PII/secret redaction proxies, AI firewall gateways, and prompt injection scanners — ideal for AI security engineers, CISOs, and platform teams building safe, compliant AI adoption pipelines.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global AI access security, GenAI DLP, and LLM guardrail market is estimated at **$2.5B–$4.0B in 2026–2027**, growing rapidly at 35%+ CAGR as enterprises race to govern shadow AI and agentic workflows. The sector is **moderately fragmented**, featuring a dual structure where large SASE/SSE incumbents (Palo Alto Networks, Zscaler, Netskope) bundle AI access controls into existing enterprise suites while specialized startups (and recent acquisitions by Cato, Tenable, and F5) compete on deep runtime guardrails and prompt-level DLP.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Palo Alto Networks AI Access Security](https://paloaltonetworks.com)** | Zero-trust AI visibility and control solution that discovers shadow GenAI usage, assesses app risk scores, and enforces real-time Data Loss Prevention (DLP) policies across employee prompts. | ~$10/user/mo (est. enterprise add-on) | Interactive web demo; EVAL license via sales | $11.48B FY26 rev (~$130B+ mkt cap) |
| **[Zscaler AI Data Protection (Zero Trust Exchange)](https://zscaler.com)** | Cloud-native security service edge (SSE) offering inline inspection of AI traffic, prompt/response DLP enforcement, browser isolation, and granular GenAI app access controls. | ~$50–$60/user/yr (est. add-on; $72+/user/yr base) | Guided PoC & live demo via sales | $3.35B FY26 rev (~$31B mkt cap) |
| **[Netskope (GenAI Security & CASB)](https://netskope.com)** | Cloud security platform providing real-time visibility into thousands of GenAI applications, inline data classification, coaching pop-ups, and sensitive upload blocking. | ~$8/user/mo (est. SSE/CASB tier) | Guided PoC pilot via sales | $850M+ TTM rev (~$16.4B mkt cap) |
| **[Harmonic Security](https://harmonic.security)** | Data protection platform for generative AI that discovers shadow AI adoption across browsers and prevents proprietary source code, financial data, and PII from leaking into public models. | ~$12/user/mo (est. enterprise) | Guided enterprise PoC via sales | ~$350M est. valuation ($76M raised) |
| **[WitnessAI](https://witness.ai)** | Enterprise AI governance and security platform enabling safe AI adoption through real-time prompt observability, policy enforcement, shadow AI discovery, and compliance auditing. | ~$15/user/mo (est. usage/per-user) | Guided enterprise PoC via sales | ~$350M est. valuation ($90M raised) |
| **[Aim Security](https://aim.security)** | Enterprise AI security platform offering centralized discovery, posture management, and runtime firewall protection for public GenAI tools, copilots, and custom LLM apps. | ~$25k/yr (est. enterprise min.) | Guided PoC via sales / AWS Marketplace | ~$325M acq. by Cato Networks |
| **[CalypsoAI](https://calypsoai.com)** | Model-agnostic AI security and red-teaming platform providing real-time inference-layer guardrails against prompt injections, toxic outputs, and confidential data exfiltration. | ~$100k/yr (enterprise marketplace min.) | Guided PoC via sales (F5) | $180M acq. by F5 |
| **[Lasso Security](https://lasso.security)** | End-to-end GenAI security suite protecting browser extensions, developer copilots, and enterprise LLM APIs against prompt injection, jailbreaks, and sensitive data exposure. | ~$20/user/mo (est. tiered) | Free trial & demo via sales | ~$175M est. valuation ($44.5M raised) |
| **[Nightfall AI](https://nightfall.ai)** | Cloud-native AI DLP platform utilizing machine learning detectors to identify, redact, and block PII, PCI, PHI, and API secrets submitted to ChatGPT, Claude, and internal LLMs. | ~$15/user/mo (est. annual) | 7-day Proof of Value (POV) via sales | ~$160M est. valuation ($60M+ raised) |
| **[Apex Security](https://apexsecurity.ai)** | AI security and governance platform monitoring user and agent interactions across SaaS AI tools and foundation model APIs to detect anomalous behavior and data leaks. | ~$20k/yr (est. enterprise min.) | Guided PoC via sales (Tenable) | ~$50M est. acq. by Tenable ($7M raised) |



## 🛠️ Open-Source GitHub Projects

- **[Open WebUI](https://github.com/open-webui/open-webui)** [![GitHub stars](https://img.shields.io/github/stars/open-webui/open-webui?style=social&color=white)](https://github.com/open-webui/open-webui/stargazers)  
  Self-hosted, RBAC-controlled ChatGPT-style internal portal preventing employees from pasting sensitive data into unapproved public AI sites.

- **[LiteLLM Proxy (with Guardrails & RBAC)](https://github.com/BerriAI/litellm)** [![GitHub stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  Open-source LLM gateway supporting centralized virtual API keys, per-user/team spend budgets, RBAC, audit logging, and pre/post-call guardrail hooks (Presidio, Lakera, Bedrock).

- **[Mitmproxy](https://github.com/mitmproxy/mitmproxy)** [![GitHub stars](https://img.shields.io/github/stars/mitmproxy/mitmproxy?style=social&color=white)](https://github.com/mitmproxy/mitmproxy/stargazers)  
  Interactive, scriptable open-source HTTPS proxy enabling security teams to inspect, log, and enforce custom Python DLP rules on outbound employee traffic to public GenAI APIs.

- **[Kong Gateway (AI Prompt Guard & Proxy Plugins)](https://github.com/Kong/kong)** [![GitHub stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers)  
  Cloud-native open-source API gateway providing centralized credential injection, regex-based prompt allow/deny lists, and token rate limiting for enterprise AI access.

- **[Langfuse](https://github.com/langfuse/langfuse)** [![GitHub stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers)  
  Open-source LLM observability, trace auditing, and prompt/response compliance logging across internal AI applications.

- **[TruffleHog (Prompt Secret Scanning)](https://github.com/trufflesecurity/trufflehog)** [![GitHub stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers)  
  High-precision open-source secret scanner adaptable into LLM proxy pipelines to detect and block accidental pasting of AWS keys, tokens, and credentials into AI prompts.

- **[Promptfoo](https://github.com/promptfoo/promptfoo)** [![GitHub stars](https://img.shields.io/github/stars/promptfoo/promptfoo?style=social&color=white)](https://github.com/promptfoo/promptfoo/stargazers)  
  Automated open-source red-teaming and CI/CD regression testing of prompt injection and PII leakage defenses.

- **[Apache APISIX (AI Plugins)](https://github.com/apache/apisix)** [![GitHub stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers)  
  High-performance open-source API gateway featuring native `ai-proxy`, `ai-rate-limiting`, and `ai-prompt-guard` plugins to inspect and restrict LLM traffic at the network edge.

- **[Garak (LLM Vulnerability Scanner)](https://github.com/NVIDIA/garak)** [![GitHub stars](https://img.shields.io/github/stars/NVIDIA/garak?style=social&color=white)](https://github.com/NVIDIA/garak/stargazers)  
  Open-source generative AI red-teaming and vulnerability scanner probing LLMs for jailbreaks, data leakage, prompt injection, and unauthorized tool execution.

- **[Portkey AI Gateway](https://github.com/Portkey-AI/gateway)** [![GitHub stars](https://img.shields.io/github/stars/Portkey-AI/gateway?style=social&color=white)](https://github.com/Portkey-AI/gateway/stargazers)  
  Lightweight open-source AI gateway written in TypeScript offering centralized key governance, request logging, rate limiting, and pluggable input/output security guardrails.

- **[Microsoft Presidio](https://github.com/microsoft/presidio)** [![GitHub stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Industry-standard open-source data protection and anonymization SDK leveraging NLP and regex recognizers to detect and redact PII before prompts reach external AI models.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  Fine-grained, policy-as-code authorization governing which users, roles, and AI agents can invoke specific models or RAG indices.

- **[NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)** [![GitHub stars](https://img.shields.io/github/stars/NVIDIA/NeMo-Guardrails?style=social&color=white)](https://github.com/NVIDIA/NeMo-Guardrails/stargazers)  
  Programmable open-source toolkit for adding topical, safety, and security guardrails to LLM-based conversational systems using Colang dialog flows and verification checks.

- **[Guardrails AI](https://github.com/guardrails-ai/guardrails)** [![GitHub stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=social&color=white)](https://github.com/guardrails-ai/guardrails/stargazers)  
  Open-source Python framework for validating, structuring, and enforcing compliance policies on LLM inputs and outputs using composable Hub validators.

- **[Helicone](https://github.com/helicone/helicone)** [![GitHub stars](https://img.shields.io/github/stars/helicone/helicone?style=social&color=white)](https://github.com/helicone/helicone/stargazers)  
  Open-source LLM observability and AI gateway platform providing centralized proxy routing, rate limiting, prompt logging, and cost/access governance.

- **[Giskard](https://github.com/Giskard-AI/giskard)** [![GitHub stars](https://img.shields.io/github/stars/Giskard-AI/giskard?style=social&color=white)](https://github.com/Giskard-AI/giskard/stargazers)  
  Open-source AI quality and security testing framework that automatically scans LLM applications for prompt injection, sensitive information disclosure, and hallucination vulnerabilities.

- **[LlamaFirewall / Purple Llama (Meta)](https://github.com/meta-llama/PurpleLlama)** [![GitHub stars](https://img.shields.io/github/stars/meta-llama/PurpleLlama?style=social&color=white)](https://github.com/meta-llama/PurpleLlama/stargazers)  
  Suite of open-source AI safety and security tools including Llama Guard, Prompt Guard (jailbreak/injection classifier), and CyberSecEval benchmarks for LLM access protection.

- **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** [![GitHub stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Comprehensive open-source security toolkit for LLMs providing input/output scanners for PII anonymization, prompt injection detection, secret scanning, and toxicity filtering.

- **[Squid Proxy / ICAP DLP Integrations](https://github.com/squid-cache/squid)** [![GitHub stars](https://img.shields.io/github/stars/squid-cache/squid?style=social&color=white)](https://github.com/squid-cache/squid/stargazers)  
  Battle-tested open-source caching and forward web proxy supporting SSL bump inspection, domain allow/block lists for Shadow AI control, and ICAP DLP filtering.

- **[Envoy AI Gateway](https://github.com/envoyproxy/ai-gateway)** [![GitHub stars](https://img.shields.io/github/stars/envoyproxy/ai-gateway?style=social&color=white)](https://github.com/envoyproxy/ai-gateway/stargazers)  
  Official open-source Envoy Proxy extension on Kubernetes Gateway API providing zero-trust traffic routing, JWT/OIDC authentication, and token rate limiting for LLM endpoints.

- **[Rebuff](https://github.com/protectai/rebuff)** [![GitHub stars](https://img.shields.io/github/stars/protectai/rebuff?style=social&color=white)](https://github.com/protectai/rebuff/stargazers)  
  Self-hardening open-source prompt injection detector combining heuristic rules, dedicated LLM classification, vector similarity databases, and canary token leak detection.

- **[Vigil LLM](https://github.com/deadbits/vigil-llm)** [![GitHub stars](https://img.shields.io/github/stars/deadbits/vigil-llm?style=social&color=white)](https://github.com/deadbits/vigil-llm/stargazers)  
  Open-source security scanner for assessing LLM prompts and responses against prompt injections, jailbreaks, and sensitive data leaks using vector-db signatures and heuristics.

- **[PyRIT (Python Risk Identification Tool for GenAI)](https://github.com/Azure/PyRIT)** [![GitHub stars](https://img.shields.io/github/stars/Azure/PyRIT?style=social&color=white)](https://github.com/Azure/PyRIT/stargazers)  
  Open-source automation framework developed by Microsoft's AI Red Team to systematically test and audit generative AI endpoints for access and safety weaknesses.

### ✨ Additional Strong Open-Source Options

- Many community **Nginx/Envoy LLM DLP Lua scripts** and **browser extension Shadow AI domain blocklists**.



**Frameworks for building custom systems**: Combine **LiteLLM Proxy** or **Envoy AI Gateway** (centralized auth & routing) with **Microsoft Presidio** (PII redaction), **LLM Guard / NeMo Guardrails** (prompt injection & safety checks), **Open Policy Agent** (RBAC authorization), and **Open WebUI + Langfuse** (governed internal chat & audit logs) for an end-to-end open-source AI access security stack.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Access-Security&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Access-Security&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome AI Access Security**! If you found this curated list helpful, please consider **starring ⭐, forking 🍴, and sharing** this repository with your team and community.

[![Sponsor](https://img.shields.io/badge/Buy%20me%20a%20coffee-Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007)
