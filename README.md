# Awesome-Workflow-Automation-Studio

## Top Workflow Automation Studio Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Visual Workflow Building, iPaaS & Self-Hosted Automation*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Workflow Automation Studios**. These tools let teams connect apps, automate repetitive processes, and orchestrate business logic through visual builders, code steps, and AI-assisted workflow generation—without writing a full application from scratch.



**Examples** include Rippling Automation Studio, Workato, Zapier, Make, Tray.io, n8n, Pipedream, Activepieces, Relay.app, Tonkean, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting automation engines, transparent integration frameworks, and privacy-respecting workflow orchestration—ideal for developers, homelab operators, and teams building vendor-neutral automation without per-task SaaS pricing or data lock-in.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global workflow automation and iPaaS market is estimated at roughly **$20B–$25B+ in 2026** (spanning enterprise iPaaS, no-code/low-code automation, and adjacent process orchestration), growing at a strong double-digit CAGR as AI-agent orchestration accelerates adoption. The sector is **moderately fragmented** rather than winner-take-all: Zapier and Make lead in SMB/prosumer breadth, Workato and Tray.io compete in enterprise governance, and open-source/self-hosted platforms like n8n and Activepieces capture developer and privacy-focused teams.

## SaaS/Hosted Platforms



- **[Rippling Automation Studio](https://developer.rippling.com/documentation/rippling-platform/developer/workflows/get-started)**  

  Automation engine built into Rippling's platform, triggering on Rippling events, schedules, dates, Slack messages, or webhooks; steps include prompting Rippling AI, calling public APIs (60s timeout), running hosted JavaScript functions, querying Rippling data, and managing custom objects; API-call steps require Platform Pro subscription .



- **[Workato](https://docs.workato.com/)**  

  Enterprise-grade iPaaS combining workflow automation with integration, API management, and on-prem connectivity; supports citizen integrators alongside IT with governance controls, Connector SDK, and pre-built MCP servers for connecting AI agents to enterprise apps .



- **[Zapier](https://zapier.com/)**  

  The most widely adopted no-code automation platform, with 8,000+ app integrations; free tier includes 100 tasks/month and two-step Classic Zaps, while paid plans unlock multi-step workflows, premium apps, and faster polling; Next Gen Zaps add AI-assisted building and Zapier MCP for agent-triggered actions .



- **[Make](https://www.make.com/)**  

  Visual-first automation platform with 3,000+ pre-built apps and a drag-and-drop Scenario Builder; 2026 releases added If-Else and Merge modules, Scenario Run Replay, subscenarios as reusable functions, Make Code (sandboxed JavaScript/Python), and MCP Server/Client support for AI agent orchestration .



- **[Tray.io](https://tray.ai/)**  

  Enterprise automation platform with 100s of pre-built connectors, custom service building via CDK, and an Insights hub for workflow health monitoring; supports callable workflows as reusable functions, webhook/form/scheduled/manual triggers, and granular error handling with external logging .



- **[Pipedream](https://pipedream.com/)**  

  Developer-first integration platform with 3,000+ integrations and full code-level control via Node.js, Python, Go, and other runtimes; Connect toolkit lets you embed integrations into your own app or AI agent, with free development mode and usage-based production pricing .



- **[Relay.app](https://www.relay.app/)**  

  Automation platform with first-class AI steps (extraction, summarization, translation, transcription, custom prompts, agentic tools) and built-in human-in-the-loop review; supports multiple model providers via bundled AI credits or direct API keys .



- **[Tonkean](https://www.tonkean.com/)**  

  AI-powered process orchestration platform for enterprise back-office workflows (procurement, legal, HR, IT); combines deterministic rules with autonomous AI agents, 200+ prebuilt integrations, and an "AI Front Door" for employee requests via Teams, Slack, or email .



## Open-Source GitHub Projects



- **[n8n](https://github.com/n8n-io/n8n)**  

  Fair-code workflow automation platform with native AI capabilities, 400+ integrations, visual building combined with custom code, and self-hosted or cloud deployment options; 208,000+ GitHub stars and active development as of late 2026 .



- **[Activepieces](https://github.com/activepieces/activepieces)**  

  MIT-licensed open-source automation platform positioned as a self-hosted Zapier alternative; 759 integrations, AI agents, MCP servers, human approvals, and TypeScript SDK for building custom pieces; runs from a single Docker container with no account required .



### Additional Strong Open-Source Options



- **dliy-io** — TypeScript/Node.js workflow automation platform with visual node editor (React Flow), 115+ pre-built integrations, AI workflow builder, and custom JavaScript/Python code nodes; Docker-deployable .

- **Node-RED** — Long-established flow-based programming tool for event-driven applications, widely used in IoT and homelab automation; lower-level than iPaaS platforms but highly extensible.



**Frameworks for building custom systems**: Combine **n8n** for a mature, self-hosted automation engine with AI capabilities, **Activepieces** if you need MIT licensing for embedding automation into a commercial product, and **Node-RED** for hardware/IoT-adjacent workflows. For developer-embedded integrations inside your own app, **Pipedream Connect** offers a hosted alternative to building connector infrastructure yourself.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Workflow automation platforms execute code and access sensitive app credentials; self-hosted solutions require proper secret management, network isolation, and audit logging.

- Free tiers have significant limits (Zapier: 100 tasks/month and two-step Zaps; Make: feature-gated plans); production workloads typically require paid tiers or self-hosted alternatives.

- Open-source licensing varies: **n8n** uses a fair-code license with commercial restrictions, while **Activepieces** is MIT-licensed for unrestricted commercial use .

- AI-assisted workflow building and agentic orchestration features are evolving rapidly; verify current capabilities and model provider compatibility before planning production deployments.



---



**Made for developers, operations teams, IT administrators, and homelab operators building transparent, self-hostable automation systems.**  

Let's make workflow automation more open, auditable, and user-controlled.
