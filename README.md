# Awesome MCP Finance 🚀

A curated list of Model Context Protocol (MCP) tools, servers, and agents specifically designed for **Financial Analysis, Algorithmic Trading, and Wealth Management**.

> **"Logic Over Luck. Code Over Hope."**

[**Visit XBSTACK for Deep-Dive Tutorials →**](https://xbstack.com/ai/how-to-build-ai-research-agent)

---

## 🧐 What is MCP in Finance?

The **Model Context Protocol (MCP)** is an open standard that enables AI models (like Claude 3.5 Sonnet, GPT-4o, or Cursor) to securely interact with local and remote financial data sources, Excel models, and trading APIs without custom integration for every agent.

In the finance world, MCP acts as the **standardized connector** between the LLM's reasoning and the hard logic of market data.

---

## 🛠️ MCP Servers for Finance

### 📊 Market Data & Finance Ops
- [**mcp-expense-approval**](https://xbstack.com/ai/how-to-build-an-ai-expense-approval-agent/) - *[Tutorial]* Automating business expense validation and multi-agent approval workflows.
- [**mcp-server-yahoo-finance**](https://github.com/modelcontextprotocol/servers/tree/main/src/yfinance) - Official MCP server for real-time stock quotes, historical data, and financial statements via Yahoo Finance.
- [**trading-signals-mcp**](https://github.com/gdietsch/trading-signals-mcp) - MCP server for market data and pre-trade context: ES futures event-risk gate, SEC insider buys, AI trade briefs. Two separate billing paths: (1) **Hosted HTTP** (`https://signals.incomefather.com/mcp`): a small anonymous daily allowance, then a free API key (100 calls/month, no card) or a paid Starter/Pro key plan; the hosted server has no access to any wallet, so going past its allowance never debits one. (2) **Optional local stdio + x402** (`npx x402-trading-signals-mcp` with your own `X402_PRIVATE_KEY`): each call is paid in USDC on Base from that wallet at its listed price ($0.005 to $0.10, e.g. `ai_trade_brief` $0.08, `pre_trade_check` $0.10). `MAX_USD_PER_CALL` (default $0.50) is a per-call cap only: it refuses any single call priced above it, but it is not a cumulative budget, and every repeated call is charged separately, so fund the wallet only with what you are willing to spend. No-funds test at a pinned revision: `git clone https://github.com/gdietsch/trading-signals-mcp && cd trading-signals-mcp && git checkout v0.1.15 && npm ci && SMOKE_NETWORK=0 npm test` (skips the network case; uses generated throwaway keys and spends nothing). [Prices](https://github.com/gdietsch/trading-signals-mcp#tools-and-prices) · [Data sources & limitations](https://github.com/gdietsch/trading-signals-mcp#disclaimer) · [Spend cap & wallet safety](https://github.com/gdietsch/trading-signals-mcp#security) · [Privacy](https://signals.incomefather.com/privacy). Informational only, not investment advice; GO/CAUTION/NO_GO verdicts are not validated recommendations, and the project has not had an independent security audit.
- [**mcp-sina-finance**](https://xbstack.com) - *[Tutorial]* How to build a custom MCP server for A-Share market data (Sina/EastMoney).
- [**LiquiLens**](https://liquilens.in/agents/) - Research on India's banks, NBFCs and co-operative lenders from public filings and RBI records, with source dates. Remote MCP at `https://api.liquilens.in/mcp`, no key.
- [**Seiche**](https://seiche.info) - Free dollar funding and money market research (SOFR, repo, reference FX) with source dates. Remote MCP at `https://api.seiche.info/mcp`.

### 📈 Quant, CRM & Sales Analysis
- [**mcp-sales-assistant**](https://xbstack.com/ai/ai-sales-assistant-vs-lead-scoring/) - *[Comparison]* Evaluating AI Sales Assistants vs AI Lead Scoring Agents for revenue optimization.
- [**mcp-lead-scoring**](https://xbstack.com/ai/how-to-build-ai-lead-scoring-agent/) - *[Tutorial]* Intent-aware lead prioritization and CRM enrichment for sales teams.
- [**mcp-crm-automation**](https://xbstack.com/ai/best-ai-agents-crm-automation/) - *[Benchmark]* Comparing AI agents for HubSpot and Salesforce orchestration in 2026.
- [**mcp-legal-audit**](https://xbstack.com/ai/how-to-build-ai-contract-review-agent/) - *[Tutorial]* Automated risk detection and clause extraction for investment agreements.
- [**mcp-quant-connect**](https://github.com/example/mcp-quant) - Connect your AI agent to QuantConnect for backtesting.
- [**mcp-doc-audit**](https://xbstack.com/ai/comparison-of-ai-document-analysis-agents/) - *[Benchmark]* Comparing AI agents for complex PDF/Annual Report parsing in 2026.
- [**mcp-log-audit**](https://xbstack.com/ai/ai-log-analysis-agent/) - *[Tutorial]* AI agents for DevOps observability and financial infrastructure monitoring.
- [**mcp-excel-bridge**](https://github.com/example/mcp-excel) - Let AI read and write complex financial models directly in `.xlsx`.

### 📰 News & Sentiment
- [**mcp-news-triage**](https://xbstack.com/ai/ai-github-issue-triage-agent/) - *[Case Study]* Using AI agents to filter and categorize market-moving news via Webhooks.
- [**mcp-meeting-audit**](https://xbstack.com/ai/how-to-build-ai-meeting-summarization-agent/) - *[Tutorial]* Transforming meeting audio into auditable financial records and TODOs.

---

## 📚 Resources & Tutorials (by XBSTACK)

We focus on building **Personal Sovereign Wealth Systems** using AI.

*   **[Bible]** [LangGraph Memory and Checkpointing: Stateful Agents for Finance](https://xbstack.com/ai/langgraph-memory-checkpointing-production-agents/) - 3380+ words durability guide.
*   **[Bible]** [How to Build an AI Expense Approval Agent: Automating Business Governance](https://xbstack.com/ai/how-to-build-an-ai-expense-approval-agent/) - 3200+ words enterprise finance guide.
*   **[Bible]** [AI Sales Assistant vs AI Lead Scoring Agent: Choosing Your Revenue Engine](https://xbstack.com/ai/ai-sales-assistant-vs-lead-scoring/) - 3500+ words revenue strategy comparison.
*   **[Bible]** [CrewAI vs AutoGen for AI Workflow Automation: The Ultimate 2026 Comparison](https://xbstack.com/ai/crewai-vs-autogen-for-workflow-automation/) - 8000+ words framework showdown.
*   **[Bible]** [How to Build an AI Vendor Management Agent: Enterprise Procurement Tutorial](https://xbstack.com/ai/how-to-build-an-ai-vendor-management-agent/) - 3500+ words SAP integration guide.
*   **[Bible]** [How to Build an AI Trading Agent: A Step-by-Step Tutorial (2026 Edition)](https://xbstack.com/ai/how-to-build-ai-trading-agent) - 4000+ words engineering guide.
*   **[Core]** [How to Build an AI Research Agent (ArXiv + Finance)](https://xbstack.com/ai/how-to-build-ai-research-agent) - 3000+ words deep dive.
*   **[Strategy]** [The 10,000,000 RMB Roadmap: Compounding Logic for Engineers](https://xbstack.com/investing/roadmap-to-ten-million)
*   **[Tool]** [Interactive Compound Interest Visualizer](https://xbstack.com/tools/compound-calculator)

---

## 🤝 Contributing

This is a community-driven list. If you've built or found an MCP server that helps with financial engineering, please open a PR!

---

## 👤 Author

**Xiaobai (小白)**
Full-stack Engineer | Rational Investor | Outdoor Enthusiast
- Website: [xbstack.com](https://xbstack.com)
- WeChat: 贵州户外

---

## 📄 License

MIT License.
