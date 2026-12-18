<!-- Repository must be named exactly like the username: NikitaG314/NikitaG314 -->

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img src="./assets/hero-dark.svg" width="100%" alt="Nikita Galeev — AI Engineer · LLM Systems · Multi-Agent Orchestration · RAG" />
  </picture>

</div>

<br />

## About

I design and ship production LLM systems end to end — hybrid RAG pipelines with regression gates, verifier-gated model escalation cascades, provider-agnostic inference layers, and multi-agent MCP workflows under strict cost, latency, and security guardrails.

&nbsp;[🌐 **Interactive AI Digital Twin & Portfolio (`twin-neon.vercel.app`) ↗**](https://twin-neon.vercel.app)

<br />

## Featured Work

<!-- Tier S Flagships (#1 Production Hybrid RAG Pipeline, #2 Verity, #3 Agent Loop) -> Tier A Core Systems (#4 Adaptive Effort Cascade, #5 Autonomous Traders, #6 AI Digital Twin v2) -> Tier B Applied Agents (#7 Sidekick, #8 Price Is Right) -->

<table>
  <tr>
    <td colspan="2" valign="top">
      <a href="https://github.com/NikitaG314/RAG-pipeline">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/card-rag-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/card-rag-light.svg" />
          <img src="./assets/card-rag-dark.svg" width="100%" alt="Production Hybrid RAG Pipeline — FastAPI service with BM25 + ChromaDB RRF, validated LLM reranking, Prometheus tracing and 150-question eval suite" />
        </picture>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/NikitaG314/AI-FactCheck">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/card-verity-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/card-verity-light.svg" />
          <img src="./assets/card-verity-dark.svg" width="100%" alt="Verity (AI-FactCheck) — Deterministic claim verification" />
        </picture>
      </a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/NikitaG314/agentic-frameworks-agent_loop">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/card-agentloop-dark.svg" />
          <source media="(prefers-color-scheme: light)" srcset="./assets/card-agentloop-light.svg" />
          <img src="./assets/card-agentloop-dark.svg" width="100%" alt="Agent Loop — Multi-framework orchestration with Playwright MCP QA" />
        </picture>
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/NikitaG314/adaptive-effort-cascade">Adaptive Effort Cascade (aec)</a> &nbsp;↗</h4>
      <p>
        <sub><code>INFERENCE ECONOMICS · EVALS</code></sub>&nbsp;&nbsp;<a href="https://github.com/NikitaG314/adaptive-effort-cascade/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/NikitaG314/adaptive-effort-cascade/ci.yml?style=flat-square&label=CI&color=10B981&labelColor=18181B" height="16" align="absmiddle" alt="CI" /></a>&nbsp;&nbsp;<a href="https://github.com/NikitaG314/escalation-cascade-Skill"><img src="https://img.shields.io/badge/SKILL.md-%E2%86%97-6366F1?style=flat-square&labelColor=18181B" height="16" align="absmiddle" alt="escalation-cascade-Skill" /></a>
      </p>
      <p>
        Verifier-gated text-to-SQL escalation harness inside a read-only SQLite sandbox under strict USD/latency caps — lifted frozen held-out accuracy (<code>n=76</code>) from <strong>63.2% to 81.6%</strong> (93.4% with bounded retry/best-of-N).
      </p>
      <p><code>Python 3.12</code> · <code>SQLite Sandbox</code> · <code>mypy --strict</code> · <code>Evals</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/NikitaG314/Autonomous-Traders">Autonomous Traders</a> &nbsp;↗</h4>
      <p>
        <sub><code>MCP · OBSERVABILITY</code></sub>&nbsp;&nbsp;<a href="https://github.com/NikitaG314/Autonomous-Traders/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/NikitaG314/Autonomous-Traders/ci.yml?style=flat-square&label=CI&color=10B981&labelColor=18181B" height="16" align="absmiddle" alt="CI" /></a>
      </p>
      <p>
        Multi-agent portfolio system orchestrating custom &amp; third-party MCP servers (Fetch, Tavily, libsql-memory, Massive), custom <code>TracingProcessor</code> span persistence, deterministic market-simulator fallback, and a FastAPI + TypeScript/Vite dashboard.
      </p>
      <p><code>Python</code> · <code>MCP</code> · <code>FastAPI</code> · <code>TypeScript / Vite</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://twin-neon.vercel.app">AI Digital Twin v2 (Live)</a> &nbsp;↗</h4>
      <p>
        <sub><code>FASTAPI · NEXT.JS · SSE AGENT</code></sub>
      </p>
      <p>
        Hybrid Next.js 16 + Python FastAPI portfolio running a tool-calling agent with multi-provider failover, SSE Markdown &amp; UI card streaming, unanswered-question telemetry, Telegram lead alerts, and a 5-layer prompt-injection firewall.
      </p>
      <p><code>Python</code> · <code>FastAPI</code> · <code>Next.js</code> · <code>SSE</code> · <code>Guardrails</code></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/NikitaG314/langchain-sidekick">Sidekick</a> &nbsp;↗</h4>
      <p><sub><code>BROWSER · GUARDRAILS &amp; HITL</code></sub></p>
      <p>
        Stateful browser-driving assistant with an evidence-checked <code>EvaluatorOutput</code> retry loop, middleware guardrails (<code>PIIMiddleware</code>, <code>ModelCallLimitMiddleware</code>), human-in-the-loop pause/resume checkpoints, and Telegram notifications.
      </p>
      <p><code>Python</code> · <code>LangChain</code> · <code>Playwright</code> · <code>Telegram</code></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h4><a href="https://github.com/NikitaG314/Price-is-right">The Price Is Right</a> &nbsp;↗</h4>
      <p><sub><code>FINE-TUNING · SERVERLESS GPU</code></sub></p>
      <p>
        Autonomous deal-discovery pipeline combining a <strong>fine-tuned Llama 3.2 3B (LoRA, 4-bit on Modal GPU)</strong>, frontier LLM + ChromaDB RAG, and a neural network estimator with persistent memory and a live 3D t-SNE Gradio dashboard.
      </p>
      <p><code>Python</code> · <code>Llama 3.2 LoRA</code> · <code>Modal</code> · <code>ChromaDB</code></p>
    </td>
  </tr>
</table>

<details>
  <summary><sub><strong>Additional Multi-Agent Systems</strong> &nbsp;·&nbsp; <code>OpenAI Agents SDK</code> · <code>CrewAI</code></sub></summary>
  <br />
  <table>
    <tr>
      <td width="50%" valign="top">
        <h4><a href="https://github.com/NikitaG314/deep_research">Deep Research</a> &nbsp;↗</h4>
        <p><sub><code>PARALLEL SEARCH · SERVICE</code></sub></p>
        <p>Concurrent multi-agent web research system built on the OpenAI Agents SDK with real-time FastAPI status streaming and automated report delivery via Telegram &amp; Email.</p>
        <p><code>Python</code> · <code>OpenAI Agents SDK</code> · <code>FastAPI</code></p>
      </td>
      <td width="50%" valign="top">
        <h4><a href="https://github.com/NikitaG314/crewai-agent-teams">CrewAI Agent Teams</a> &nbsp;↗</h4>
        <p><sub><code>ROLE-BASED CREWS</code></sub></p>
        <p>Collaborative multi-role engineering crews that turn plain-text product specs into verified Python backends, Gradio interfaces, and passing <code>unittest</code> suites.</p>
        <p><code>Python</code> · <code>CrewAI</code> · <code>Multi-Agent</code></p>
      </td>
    </tr>
  </table>
</details>

<br />

## Engineering Practice

| Domain | Approach |
| :--- | :--- |
| **Inference Economics** | Verifier-gated effort &amp; model cascades, cost-accuracy Pareto analysis, pre-call USD/latency caps, prompt-cache-aware routing |
| **LLM Integration** | Provider-agnostic adapters (Anthropic, OpenAI, Gemini, DeepSeek, Groq, OpenRouter) with spend ledgers, retries, and fallbacks |
| **Agentic Systems** | Tool use, custom &amp; third-party MCP servers, evaluator-verifier loops, multi-framework orchestration, reusable `SKILL.md` packages |
| **Agent Reliability** | Call budgets, concurrency gates, bounded repair rounds, read-only SQLite `set_authorizer` sandboxes, SSRF &amp; prompt-injection defense |
| **Structured Output** | Strict schema-validated responses (Pydantic / Zod / JSON Schema) and middleware PII/safety guardrails |
| **RAG &amp; Fine-Tuning** | LLM-assisted chunking, hybrid BM25 + vector retrieval, reranking, 100% verbatim citation checks, QLoRA fine-tuning on Modal |
| **Evaluation &amp; Delivery** | Frozen held-out splits, paired bootstrap / McNemar / Holm-Bonferroni stats, Playwright MCP browser QA, `mypy --strict`, Docker &amp; CI |

<br />

## Tech Stack

<table>
  <tr>
    <td width="180"><strong>Languages</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Python-18181B?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
      <img src="https://img.shields.io/badge/TypeScript-18181B?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
    </td>
  </tr>
  <tr>
    <td><strong>LLM &amp; Fine-Tuning</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Anthropic-18181B?style=flat-square&logo=anthropic&logoColor=FFFFFF" alt="Anthropic" />
      <img src="https://img.shields.io/badge/OpenAI-18181B?style=flat-square&logo=openai&logoColor=FFFFFF" alt="OpenAI" />
      <img src="https://img.shields.io/badge/Gemini-18181B?style=flat-square&logo=googlegemini&logoColor=4285F4" alt="Gemini" />
      <img src="https://img.shields.io/badge/DeepSeek-18181B?style=flat-square" alt="DeepSeek" />
      <img src="https://img.shields.io/badge/Llama%203.2%20LoRA-18181B?style=flat-square&logo=meta&logoColor=0668E1" alt="Llama 3.2 LoRA" />
      <img src="https://img.shields.io/badge/Groq-18181B?style=flat-square" alt="Groq" />
      <img src="https://img.shields.io/badge/OpenRouter-18181B?style=flat-square" alt="OpenRouter" />
    </td>
  </tr>
  <tr>
    <td><strong>Agent Frameworks</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Google%20ADK-18181B?style=flat-square&logo=google&logoColor=4285F4" alt="Google ADK" />
      <img src="https://img.shields.io/badge/LangGraph-18181B?style=flat-square&logo=langchain&logoColor=FFFFFF" alt="LangGraph" />
      <img src="https://img.shields.io/badge/OpenAI%20Agents%20SDK-18181B?style=flat-square&logo=openai&logoColor=FFFFFF" alt="OpenAI Agents SDK" />
      <img src="https://img.shields.io/badge/LangChain-18181B?style=flat-square&logo=langchain&logoColor=FFFFFF" alt="LangChain" />
      <img src="https://img.shields.io/badge/CrewAI-18181B?style=flat-square" alt="CrewAI" />
      <img src="https://img.shields.io/badge/AWS%20Strands-18181B?style=flat-square&logo=amazonaws&logoColor=FF9900" alt="AWS Strands" />
      <img src="https://img.shields.io/badge/Pydantic%20AI-18181B?style=flat-square&logo=pydantic&logoColor=E92063" alt="Pydantic AI" />
      <img src="https://img.shields.io/badge/Agno-18181B?style=flat-square" alt="Agno" />
      <img src="https://img.shields.io/badge/LiteLLM-18181B?style=flat-square" alt="LiteLLM" />
      <img src="https://img.shields.io/badge/MCP-18181B?style=flat-square" alt="MCP" />
    </td>
  </tr>
  <tr>
    <td><strong>Backend &amp; Data</strong></td>
    <td>
      <img src="https://img.shields.io/badge/FastAPI-18181B?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Next.js-18181B?style=flat-square&logo=nextdotjs&logoColor=FFFFFF" alt="Next.js" />
      <img src="https://img.shields.io/badge/Vite-18181B?style=flat-square&logo=vite&logoColor=646CFF" alt="Vite" />
      <img src="https://img.shields.io/badge/PostgreSQL-18181B?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
      <img src="https://img.shields.io/badge/SQLite-18181B?style=flat-square&logo=sqlite&logoColor=38BDF8" alt="SQLite" />
      <img src="https://img.shields.io/badge/ChromaDB-18181B?style=flat-square" alt="ChromaDB" />
      <img src="https://img.shields.io/badge/Zod-18181B?style=flat-square&logo=zod&logoColor=3E67B1" alt="Zod" />
    </td>
  </tr>
  <tr>
    <td><strong>Infra, QA &amp; CI</strong></td>
    <td>
      <img src="https://img.shields.io/badge/Docker-18181B?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
      <img src="https://img.shields.io/badge/Modal%20GPU-18181B?style=flat-square" alt="Modal GPU" />
      <img src="https://img.shields.io/badge/Playwright-18181B?style=flat-square&logo=playwright&logoColor=2EAD33" alt="Playwright" />
      <img src="https://img.shields.io/badge/Gradio-18181B?style=flat-square&logo=gradio&logoColor=FF7C00" alt="Gradio" />
      <img src="https://img.shields.io/badge/uv-18181B?style=flat-square&logo=uv&logoColor=DE5FE9" alt="uv" />
      <img src="https://img.shields.io/badge/Ruff-18181B?style=flat-square&logo=ruff&logoColor=D7FF64" alt="Ruff" />
      <img src="https://img.shields.io/badge/mypy%20----strict-18181B?style=flat-square" alt="mypy --strict" />
      <img src="https://img.shields.io/badge/GitHub%20Actions-18181B?style=flat-square&logo=githubactions&logoColor=2088FF" alt="GitHub Actions" />
    </td>
  </tr>
</table>
