![Awesome Workflow Automation Studio Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome-Workflow-Automation-Studio

## 🌐 Top Workflow Automation Studio Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Visual Workflow Building, iPaaS & Self-Hosted Automation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Workflow Automation Studios**. These tools let teams connect apps, automate repetitive processes, and orchestrate business logic through visual builders, code steps, and AI-assisted workflow generation—without writing a full application from scratch.

**Examples** include Rippling Automation Studio, Zapier, Workato, Pipedream, Tonkean, Tray.io, Make, Relay.app, and their open-source equivalents (n8n, Huginn, Kestra, Activepieces, Node-RED, Windmill, Trigger.dev, and Automatisch).

**Open-source emphasis**: This section is heavily expanded with major active projects for self-hosting automation engines, transparent integration frameworks, and privacy-respecting workflow orchestration—ideal for developers, homelab operators, and teams building vendor-neutral automation without per-task SaaS pricing or data lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global workflow automation and iPaaS market is estimated at roughly **$20B–$25B+ in 2026** (spanning enterprise iPaaS, no-code/low-code automation, and adjacent process orchestration), growing at a strong double-digit CAGR as AI-agent orchestration accelerates adoption. The sector is **moderately fragmented** rather than winner-take-all: Zapier and Make lead in SMB/prosumer breadth, Workato and Tray.io compete in enterprise governance, and open-source/self-hosted platforms like n8n and Activepieces capture developer and privacy-focused teams.

## ☁️ SaaS / Hosted Platforms

Sorted descending by company size (valuation / ARR / backing):

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Rippling Automation Studio](https://developer.rippling.com/documentation/rippling-platform/developer/workflows/get-started)** | Automation engine built into Rippling's platform, triggering on Rippling events, schedules, Slack messages, or webhooks; includes AI prompts, 60s API calls, and hosted JS functions. | **$8/user/month** base platform + modular add-ons (Platform Pro required for API-call steps) | **14-day limited sandbox/trial** for select IT/identity modules; no permanent free tier for core suite | **~$16.8B valuation** ($1B+ ARR) |
| **[Zapier](https://zapier.com/)** | Widely adopted no-code automation platform with 8,000+ app integrations, AI-assisted Next Gen Zaps, and Zapier MCP for agent-triggered actions. | **$19.99/month** (billed annually; $29.99/mo monthly) for Professional (750 tasks/mo) | **Forever Free:** 100 tasks/month, restricted to 2-step Zaps | **~$5B valuation** ($310M+ ARR) |
| **[Workato](https://docs.workato.com/)** | Enterprise-grade iPaaS combining workflow automation, API management, on-prem connectivity, Connector SDK, and pre-built MCP servers. | **$75/month** (self-service Pro tier; enterprise median ~$64,500/year) | **Free tier:** One-time grant of 50,000 credits to build and test recipes | **~$1.7B valuation** ($150M+ ARR) |
| **[Pipedream](https://pipedream.com/)** | Developer-first integration platform with 3,000+ integrations, Node.js/Python/Go runtimes, and Connect toolkit for embedding integrations into apps/AI agents. | **$99/month** (Startup plan billed annually; $150/mo monthly) for 100 end users & 10,000 credits | **Forever Free (Dev only):** $0 for 3,000+ connectors & MCP servers in dev mode with daily test credit limits; no external prod traffic | **Acquired by Workday** (late 2025) |
| **[Tonkean](https://www.tonkean.com/)** | AI-powered process orchestration for enterprise back-office workflows (procurement, legal, HR, IT) with 200+ integrations and an AI Front Door. | **$10,000/month** (Standard/Mission Critical flat rate, billed annually, ~10 makers) | **Guided Free Trial / PoC** upon sales request (duration scoped per PoC); no self-serve free tier | **Acquired by Coupa** (May 2026; $50M Series B prior) |
| **[Tray.io](https://tray.ai/)** | Enterprise automation platform with 100s of connectors, CDK for custom services, Insights hub, callable workflows, and granular error handling. | **$50/month** (self-service builder entry; mid-market packages ~$18,000–$37,000/year) | **Limited Free Trial / Builder tier** with capped workflow runs; no unlimited free production tier | **~$164M total funding** |
| **[Make](https://www.make.com/)** | Visual-first automation platform with 3,000+ apps, drag-and-drop Scenario Builder, If-Else/Merge modules, Make Code (JS/Python), and MCP support. | **$12/month** (Core plan billed annually; $16/mo monthly) for 10,000 credits | **Forever Free:** 1,000 credits/month, minimum 15-minute scenario interval | **Privately held** (backed by PSG Equity) |
| **[Relay.app](https://www.relay.app/)** | Automation platform with first-class AI steps (extraction, summarization, agentic tools) and built-in human-in-the-loop review. | **$19/user/month** (Professional plan billed annually) | **Forever Free:** Capped at 2 active workflows, limited monthly execution steps & daily AI builder credits | **VC-backed** (private) |

## 🛠️ Open-Source GitHub Projects

Sorted descending by GitHub Stars_Count:

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Fair-code workflow automation platform with native AI capabilities, 400+ integrations, visual building combined with custom code, and self-hosted or cloud deployment options.

- **[Huginn](https://github.com/huginn/huginn)** [![GitHub_Stars](https://img.shields.io/github/stars/huginn/huginn?style=social&color=white)](https://github.com/huginn/huginn/stargazers)  
  Self-hosted system for building agents that monitor and act on your behalf—scraping websites, watching events, and triggering automated workflows across the web.

- **[Kestra](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Infinitely scalable, event-driven orchestration and scheduling platform with declarative YAML workflows, visual topology, and 500+ plugins.

- **[Activepieces](https://github.com/activepieces/activepieces)** [![GitHub_Stars](https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white)](https://github.com/activepieces/activepieces/stargazers)  
  MIT-licensed open-source automation platform positioned as a self-hosted Zapier alternative; 759+ integrations, AI agents, MCP servers, human approvals, and TypeScript SDK.

- **[Node-RED](https://github.com/node-red/node-red)** [![GitHub_Stars](https://img.shields.io/github/stars/node-red/node-red?style=social&color=white)](https://github.com/node-red/node-red/stargazers)  
  Long-established flow-based programming tool for event-driven applications, widely used in IoT and homelab automation; highly extensible via community nodes.

- **[Windmill](https://github.com/windmill-labs/windmill)** [![GitHub_Stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers)  
  Open-source developer platform and workflow engine that turns scripts (Python, TypeScript, Go, Bash, SQL) into auto-generated UIs, APIs, and DAG workflows.

- **[Trigger.dev](https://github.com/triggerdotdev/trigger.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/triggerdotdev/trigger.dev?style=social&color=white)](https://github.com/triggerdotdev/trigger.dev/stargazers)  
  Open-source background jobs and long-running AI/workflow platform built for TypeScript developers, featuring durable execution, retries, and observability.

- **[Automatisch](https://github.com/automatisch/automatisch)** [![GitHub_Stars](https://img.shields.io/github/stars/automatisch/automatisch?style=social&color=white)](https://github.com/automatisch/automatisch/stargazers)  
  Open-source Zapier alternative focused on privacy and self-hosting, enabling businesses to connect apps and automate workflows without third-party data sharing.

**Frameworks for building custom systems**: Combine **n8n** for a mature, self-hosted automation engine with AI capabilities, **Activepieces** if you need MIT licensing for embedding automation into a commercial product, **Windmill** or **Trigger.dev** for code-first durable workflows, and **Node-RED** for hardware/IoT-adjacent workflows.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Workflow-Automation-Studio&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Workflow-Automation-Studio&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Workflow-Automation-Studio**! If this curated list helped you discover the right automation platform or saved you research time, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing your favorite tools
- 📢 **Sharing** it with your team and community
- ☕ **Buying a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Workflow automation platforms execute code and access sensitive app credentials; self-hosted solutions require proper secret management, network isolation, and audit logging.
- Free tiers have significant limits (e.g., Zapier: 100 tasks/month and two-step Zaps; Make: 1,000 credits/month); production workloads typically require paid tiers or self-hosted alternatives.
- Open-source licensing varies: **n8n** uses a fair-code license with commercial restrictions, while **Activepieces** is MIT-licensed for unrestricted commercial use.
- AI-assisted workflow building and agentic orchestration features are evolving rapidly; verify current capabilities and model provider compatibility before planning production deployments.

---

**Made for developers, operations teams, IT administrators, and homelab operators building transparent, self-hostable automation systems.**  
Let's make workflow automation more open, auditable, and user-controlled.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Workflow-Automation-Studio&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Workflow-Automation-Studio_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Workflow-Automation-Studio_growth.svg">
  </picture>
</a>
