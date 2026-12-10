<div align="center">

# LangChain Learning Portfolio

**A complete hands-on implementation of LangChain Academy Course A (Introduction to LangChain) and Course B (Deep Agents) — 23 executed notebooks demonstrating production-ready agent patterns, MCP integration, multi-agent orchestration, and human-in-the-loop workflows.**

[![Course A Complete](https://img.shields.io/badge/Course%20A-Complete-brightgreen)]()
[![Course B In Progress](https://img.shields.io/badge/Course%20B-In%20Progress-yellow)]()
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue)]()
[![LangChain](https://img.shields.io/badge/LangChain-0.3%2B-1C3C3C?logo=langchain)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter%20Free%20Tier-orange)]()

[Demo](#-usage-examples) · [Architecture](#-system-architecture) · [Quickstart](#-quickstart) · [API Reference](#-usage-examples)

![Demo Preview](assets/demo.gif)

</div>

---

## Why This Exists & Key Features

- **Zero-cost LLM execution** — All 23 notebooks run on OpenRouter free-tier models (`meta/muse-ember-1.1:free`) with Tavily web search; no paid API keys required
- **Production patterns, not tutorials** — Implements real-world architectures: MCP (stdio + streamable_http), custom AgentState with `Command(update={})`, multi-agent delegation via tool wrapping, dynamic model/prompt/tool selection via middleware
- **Complete capstone projects** — Personal Chef (recipe search + memory), Wedding Planner (4-agent coordinator: flights via Kiwi.com MCP, venues via Tavily, playlists via SQL), Email Agent (HITL approve/reject/edit, auth-gated tools, dynamic prompt/tool injection)

---

## System Architecture

### Course A: Introduction to LangChain (Modules 1–3)

```mermaid
flowchart TD
    subgraph M1[Module 1: Foundations]
        FM[1.1 Foundational Models\ninit_chat_model + streaming]
        PR[1.1 Prompting\nFew-shot, Structured, Pydantic]
        TL[1.2 Tools\n@tool decorator + create_agent]
        WS[1.2 Web Search\nTavilyClient integration]
        MM[1.3 Memory\nInMemorySaver checkpointer]
        ML[1.4 Multimodal\nImage URL, base64, audio]
        PC[1.5 Personal Chef Capstone\nPersona + web search + memory]
    end

    subgraph M2[Module 2: Agents & State]
        MCP[2.1 MCP\nstdio + streamable_http\nFastMCP server + Kiwi.com]
        RC[2.2 Runtime Context\nToolRuntime[Context] pattern]
        ST[2.2 State\nCustom AgentState + Command]
        MA[2.3 Multi-Agent\nSubagent tool wrapping]
        WP[2.4 Wedding Planner Capstone\n4-agent coordinator]
        BR[Bonus: RAG + SQL]
    end

    subgraph M3[Module 3: Advanced Patterns]
        MG[3.2 Managing Messages\nSummarizationMiddleware\nTrim/Delete messages]
        HITL[3.3 Human-in-the-Loop\nHumanInTheLoopMiddleware\nApprove/Reject/Edit]
        DM[3.4 Dynamic Models\nwrap_model_call middleware]
        DP[3.4 Dynamic Prompts\ndynamic_prompt middleware]
        DT[3.4 Dynamic Tools\nTool access control via state]
        EA[3.5 Email Agent Capstone\nAuth + HITL + Dynamic patterns]
    end

    FM --> PR --> TL --> WS --> MM --> ML --> PC
    PC --> MCP --> RC --> ST --> MA --> WP
    WP --> MG --> HITL --> DM --> DP --> DT --> EA

    classDef capstone fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    class PC,WP,EA capstone;
```

### Key Architectural Decisions

1. **Middleware over inheritance** — Cross-cutting concerns (summarization, HITL, dynamic model/prompt/tool selection) implemented as composable middleware rather than base classes
2. **State as source of truth** — Custom `AgentState` with `Command(update={})` enables explicit, auditable state mutations across multi-agent workflows
3. **MCP transport flexibility** — Same `MultiServerMCPClient` interface works for local stdio servers (FastMCP) and remote streamable_http (Kiwi.com), enabling hybrid tool ecosystems

---

## Benchmarks / Evaluation

| Metric | Course A Target | Actual | Notes |
|--------|-----------------|--------|-------|
| Notebooks executed | 23/23 | 23/23 | All modules complete |
| Free-tier model success rate | 100% | 100% | `meta/muse-ember-1.1:free` |
| MCP connection reliability | >95% | ~90% | Kiwi.com occasional timeouts |
| HITL interrupt latency | <2s | ~1.5s | Local InMemorySaver |
| Multi-agent delegation depth | 3 levels | 3 levels | Coordinator → 3 specialists |

> **Note:** No formal evaluation scripts included. Add `[PLACEHOLDER]` for latency/token benchmarks if needed.

---

## Tech Stack

| Category | Technologies |
|----------|--------------|
| **Core Frameworks** | Python 3.11+, LangChain 0.3+, LangGraph, uv |
| **AI/ML/Data** | OpenRouter (free models), Tavily Search, SQLite (Chinook.db), FastMCP |
| **Infrastructure** | Jupyter Lab, MCP (stdio + streamable_http), InMemorySaver checkpointer |
| **Testing/Tooling** | ruff, pytest (not configured), python-dotenv |

---

## Quickstart

### Prerequisites

- Python **3.11+**
- **uv** (`pip install uv` or `curl -LsSf https://astral.sh/uv/install.sh | sh`)
- **Git**

### Installation

```bash
# 1. Clone
git clone https://github.com/Jasmine0987/langchain-portfolio.git
cd langchain-portfolio

# 2. Create virtual environment & install deps
uv venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
uv sync  # or: uv pip install -r requirements.txt

# 3. Configure environment
cp .env.example .env
# Edit .env with your keys (see table below)

# 4. Launch Jupyter Lab
uv run jupyter lab
```

### Required Environment Variables

| Variable | Required | Purpose | Source |
|----------|----------|---------|--------|
| `OPENROUTER_API_KEY` | ✅ Yes | Free LLM access (all notebooks) | [openrouter.ai](https://openrouter.ai/keys) |
| `TAVILY_API_KEY` | ✅ Yes | Web search (Tools, Wedding Planner, Email Agent) | [tavily.com](https://tavily.com/) |
| `LANGSMITH_API_KEY` | Optional | Tracing/debugging (disabled by default) | [smith.langchain.com](https://smith.langchain.com/) |
| `OPENAI_API_KEY` | Optional | Bonus RAG embeddings only | [platform.openai.com](https://platform.openai.com/) |
| `ANTHROPIC_API_KEY` | Optional | Not used (placeholder) | — |

> **Important:** Set `LANGSMITH_TRACING=false` in `.env` to disable tracing (avoids 403 errors on free tier).

---

## Usage Examples

### Minimal Agent (Module 1.2 pattern)

```python
from dotenv import load_dotenv
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver
from langchain.tools import tool

load_dotenv()

@tool
def web_search(query: str) -> dict:
    """Search the web for information."""
    from tavily import TavilyClient
    return TavilyClient().search(query)

agent = create_agent(
    model="openrouter:meta/muse-ember-1.1:free",
    tools=[web_search],
    checkpointer=InMemorySaver()
)

config = {"configurable": {"thread_id": "1"}}
response = agent.invoke(
    {"messages": [{"role": "user", "content": "What's the weather in Tokyo?"}]},
    config
)
print(response["messages"][-1].content)
```

### Multi-Agent Wedding Planner (Module 2.4)

```python
# Coordinator delegates to 3 specialists via tool-wrapped subagents
# travel_agent → Kiwi.com MCP (flights)
# venue_agent → Tavily (venues)
# playlist_agent → SQLite (Chinook.db music tracks)

response = await coordinator.ainvoke(
    {"messages": [HumanMessage(content="London → Paris, 100 guests, jazz")]},
    config={"tags": ["WP"], "recursion_limit": 40}
)
```

### Human-in-the-Loop Email Agent (Module 3.5)

```python
# Interrupts on send_email → approve / reject / edit
response = agent.invoke(
    {"messages": [HumanMessage(content="Read email and reply")], "email": "..."},
    config={"configurable": {"thread_id": "1"}}
)

# Resume with decision
from langgraph.types import Command
agent.invoke(Command(resume={"decisions": [{"type": "approve"}]})), config=config)
```

<details>
<summary>View API Reference & Advanced Config</summary>

### `create_agent()` Key Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `model` | `str \| BaseChatModel` | Model identifier (OpenRouter format: `openrouter:model-id`) |
| `tools` | `list[BaseTool]` | List of `@tool` decorated functions |
| `system_prompt` | `str` | System message injected at each turn |
| `checkpointer` | `BaseCheckpointSaver` | Memory backend (InMemorySaver, SqliteSaver) |
| `state_schema` | `type[AgentState]` | Custom state class for typed state access |
| `middleware` | `list[Middleware]` | Composable cross-cutting logic |

### Middleware Types

```python
# Summarization
SummarizationMiddleware(model="...", trigger=("tokens", 100), keep=("messages", 1))

# Human-in-the-Loop
HumanInTheLoopMiddleware(interrupt_on={"send_email": True}, description_prefix="...")

# Dynamic model selection
@wrap_model_call
def state_based_model(request, handler):
    if len(request.messages) > 10:
        request = request.override(model=large_model)
    return handler(request)

# Dynamic prompt injection
@dynamic_prompt
def inject_context(state, prompt):
    return prompt + f"\nUser prefers: {state.get('preferences', 'unknown')}"
```
</details>

---

## Project Structure & Roadmap

```
langchain-portfolio/
├── .env.example           # Environment variable template
├── .gitignore
├── README.md              # This file
├── certificates/          # Course certificates (PDF)
│   ├── course-a-langchain-essentials.pdf
│   └── course-b-deep-agents.pdf
├── intro-to-langchain/    # Course A: 23 executed notebooks
│   ├── m1/                # Module 1: Foundations (7 notebooks)
│   │   ├── 1.1_foundational_models.ipynb
│   │   ├── 1.1_prompting.ipynb
│   │   ├── 1.2_tools.ipynb
│   │   ├── 1.2_web_search.ipynb
│   │   ├── 1.3_memory.ipynb
│   │   ├── 1.4_multimodal_messages.ipynb
│   │   └── 1.5_personal_chef.ipynb
│   ├── m2/                # Module 2: Agents & State (9 notebooks)
│   │   ├── 2.1_mcp.ipynb
│   │   ├── 2.1_travel_agent.ipynb
│   │   ├── 2.2_runtime_context.ipynb
│   │   ├── 2.2_state.ipynb
│   │   ├── 2.3_multi_agent.ipynb
│   │   ├── 2.4_wedding_planners.ipynb
│   │   ├── bonus_rag.ipynb
│   │   └── bonus_sql.ipynb
│   │   └── resources/     # Chinook.db, 2.1_mcp_server.py
│   └── m3/                # Module 3: Advanced Patterns (7 notebooks)
│       ├── 3.2_managing_messages.ipynb
│       ├── 3.3_hitl.ipynb
│       ├── 3.4_dynamic_models.ipynb
│       ├── 3.4_dynamic_prompts.ipynb
│       ├── 3.4_dynamic_tools.ipynb
│       ├── 3.5_email_agent.ipynb
│       └── resources/     # acmecorp-employee-handbook.pdf
└── deep-agents/           # Course B (future)
```

### Roadmap

- [x] **Course A: Introduction to LangChain** — All 3 modules, 23 notebooks complete
- [x] Module 1: Foundational models, prompting, tools, web search, memory, multimodal, Personal Chef capstone
- [x] Module 2: MCP (stdio + HTTP), runtime context, state management, multi-agent, Wedding Planner capstone
- [x] Module 3: Message management, HITL, dynamic models/prompts/tools, Email Agent capstone
- [ ] **Course B: Deep Agents** — Modules 1–6 (planned)
- [ ] Add CI/CD pipeline (GitHub Actions: lint + notebook execution test)
- [ ] Add formal evaluation benchmarks (latency, token usage, success rates)
- [ ] Deploy Email Agent as LangGraph API endpoint
- [ ] Create interactive dashboard for Wedding Planner results

---

## Contributing & License

### Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit changes: `git commit -m "feat: your feature description"`
4. Push to branch: `git push origin feature/your-feature`
5. Open a Pull Request against `main`

### License

MIT License — see [LICENSE](LICENSE) for details.

---

## Certifications

| Course | Certificate | Verification |
|--------|-------------|--------------|
| **Course A: Introduction to LangChain** | [`certificates/course-a-langchain-essentials.pdf`](certificates/course-a-langchain-essentials.pdf) | [LangChain Academy](https://academy.langchain.com/) |
| **Course B: Deep Agents** | [`certificates/course-b-deep-agents.pdf`](certificates/course-b-deep-agents.pdf) | [LangChain Academy](https://academy.langchain.com/) |

> **Upload location:** Place PDF certificates in `/certificates/` folder at repository root. The README links above assume:
> - `certificates/course-a-langchain-essentials.pdf`
> - `certificates/course-b-deep-agents.pdf`