<div align="center">

# LangChain Learning Portfolio

**Complete hands-on implementation of LangChain Academy Course A (Introduction to LangChain) and Course B (Deep Agents) — 23 executed notebooks demonstrating production-ready agent patterns, MCP integration, multi-agent orchestration, and human-in-the-loop workflows.**

[![Course A Complete](https://img.shields.io/badge/Course%20A-Complete-brightgreen)]()
[![Course B In Progress](https://img.shields.io/badge/Course%20B-In%20Progress-yellow)]()
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue)]()
[![LangChain](https://img.shields.io/badge/LangChain-0.3%2B-1C3C3C?logo=langchain)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter%20Free%20Tier-orange)]()

[Architecture](#-system-architecture) · [Quickstart](#-quickstart) · [Usage](#-usage-patterns) · [Certificates](#-certifications)

</div>

---

## System Architecture

### Course A: Three Modules — Dependency Flow

```mermaid
flowchart TD
    subgraph M1[Module 1: Foundations]
        direction TB
        FM[1.1 Foundational Models<br/>init_chat_model + streaming]
        PR[1.1 Prompting<br/>Few-shot, Structured, Pydantic]
        TL[1.2 Tools<br/>@tool + create_agent]
        WS[1.2 Web Search<br/>TavilyClient]
        MM[1.3 Memory<br/>InMemorySaver]
        ML[1.4 Multimodal<br/>Image URL, base64, audio]
        PC[1.5 Personal Chef<br/>Persona + search + memory]
    end

    subgraph M2[Module 2: Agents & State]
        direction TB
        MCP[2.1 MCP<br/>stdio + streamable_http]
        RC[2.2 Runtime Context<br/>ToolRuntime[Context]]
        ST[2.2 State<br/>AgentState + Command]
        MA[2.3 Multi-Agent<br/>Subagent tool wrapping]
        WP[2.4 Wedding Planner<br/>4-agent coordinator]
        BR[Bonus: RAG + SQL]
    end

    subgraph M3[Module 3: Advanced Patterns]
        direction TB
        MG[3.2 Messages<br/>SummarizationMiddleware<br/>Trim/Delete]
        HITL[3.3 HITL<br/>HumanInTheLoopMiddleware<br/>Approve/Reject/Edit]
        DM[3.4 Dynamic Models<br/>wrap_model_call]
        DP[3.4 Dynamic Prompts<br/>dynamic_prompt]
        DT[3.4 Dynamic Tools<br/>State-gated access]
        EA[3.5 Email Agent<br/>Auth + HITL + Dynamic]
    end

    FM --> PR --> TL --> WS --> MM --> ML --> PC
    PC --> MCP --> RC --> ST --> MA --> WP
    WP --> MG --> HITL --> DM --> DP --> DT --> EA

    classDef capstone fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef core fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px;
    class PC,WP,EA capstone;
    class FM,PR,TL,WS,MM,ML,MCP,RC,ST,MA,MG,HITL,DM,DP,DT core;
```

---

### MCP Architecture: Dual Transport

```mermaid
flowchart LR
    subgraph Client[MultiServerMCPClient]
        direction TB
        CLIENT[Client Code]
    end

    subgraph Local[Local stdio Server]
        direction TB
        MCP_SERVER[FastMCP Server<br/>2.1_mcp_server.py]
        TOOLS_L[get_weather<br/>get_time<br/>search_docs]
        RESOURCES_L[resource://config<br/>resource://schema]
        PROMPTS_L[prompt://weather<br/>prompt://greeting]
    end

    subgraph Remote[Remote streamable_http]
        direction TB
        KIWI[Kiwi.com MCP<br/>https://mcp.kiwi.com]
        FLIGHTS[search_flights<br/>get_airports<br/>get_airlines]
    end

    CLIENT -.->|stdio<br/>subprocess| MCP_SERVER
    CLIENT -.->|HTTPS<br/>streamable_http| KIWI
    MCP_SERVER --> TOOLS_L
    MCP_SERVER --> RESOURCES_L
    MCP_SERVER --> PROMPTS_L
    KIWI --> FLIGHTS

    classDef transport fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    class MCP_SERVER,KIWI transport;
```

---

### Wedding Planner: 4-Agent Coordinator Pattern

```mermaid
sequenceDiagram
    participant User
    participant Coordinator
    participant State[WeddingState]
    participant Travel[travel_agent<br/>Kiwi.com MCP]
    participant Venue[venue_agent<br/>Tavily Search]
    participant Playlist[playlist_agent<br/>Chinook.db SQL]

    User->>Coordinator: "London→Paris, 100 guests, jazz"
    Coordinator->>State: update_state(origin, destination, guest_count, genre)
    State-->>Coordinator: state updated
    
    par Parallel Delegation
        Coordinator->>Travel: search_flights(origin, destination)
        Travel->>KIWI: MCP search_flights
        KIWI-->>Travel: flight options
        Travel-->>Coordinator: best flights
    and
        Coordinator->>Venue: search_venues(destination, guest_count)
        Venue->>Tavily: web_search (max 12 calls)
        Tavily-->>Venue: venue results
        Venue-->>Coordinator: top venues
    and
        Coordinator->>Playlist: suggest_playlist(genre)
        Playlist->>SQLite: query_playlist_db
        SQLite-->>Playlist: jazz tracks
        Playlist-->>Coordinator: curated playlist
    end
    
    Coordinator->>User: Coordinated wedding plan
```

---

### HITL: Interrupt → Resume Cycle

```mermaid
stateDiagram-v2
    [*] --> AgentRunning: agent.invoke()
    AgentRunning --> ToolCall: Model calls send_email
    ToolCall --> Interrupted: HumanInTheLoopMiddleware<br/>interrupt_on={send_email: true}
    Interrupted --> HumanReview: __interrupt__ returned<br/>{action_requests: [{name, args}]}
    
    HumanReview --> Approved: User clicks Approve
    HumanReview --> Rejected: User clicks Reject + reason
    HumanReview --> Edited: User clicks Edit + new args
    
    Approved --> ToolExec: Tool executes with original args
    Rejected --> AgentResume: Agent receives rejection message
    Edited --> ToolExec: Tool executes with edited args
    
    ToolExec --> AgentResume: ToolMessage added to state
    AgentResume --> AgentRunning: Continue graph execution
    AgentRunning --> [*]: Final response
```

---

### State Management: Command(update={}) Pattern

```mermaid
flowchart TD
    subgraph Tool[Tool Function]
        direction TB
        INPUT[Tool Args + Runtime]
        CHECK{Check runtime.state<br/>or runtime.tool_call_id}
        UPDATE[Command(update={<br/>  "key": value,<br/>  "messages": [ToolMessage(...)]<br/>})]
    end

    subgraph Graph[LangGraph Engine]
        direction TB
        RECEIVE[Receive Command]
        MERGE[Merge update into State]
        NEXT[Continue to next node]
    end

    INPUT --> CHECK
    CHECK --> UPDATE
    UPDATE --> RECEIVE
    RECEIVE --> MERGE
    MERGE --> NEXT

    classDef command fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    class UPDATE command;
```

---

### Dynamic Middleware Chain

```mermaid
flowchart LR
    subgraph Request[ModelRequest]
        MSG[messages]
        TOOLS[tools]
        SYS[system_message]
        STATE[state]
    end

    subgraph Chain[Middleware Chain]
        direction TB
        MW1[SummarizationMiddleware<br/>trigger: tokens>100<br/>keep: last 1 msg]
        MW2[HumanInTheLoopMiddleware<br/>interrupt_on: send_email]
        MW3[wrap_model_call<br/>state_based_model()]
        MW4[dynamic_prompt<br/>inject_context()]
        MW5[dynamic_tools<br/>filter_by_state()]
    end

    subgraph Handler[Model Handler]
        EXEC[Execute LLM Call]
    end

    Request --> MW1 --> MW2 --> MW3 --> MW4 --> MW5 --> Handler
    Handler -->|ModelResponse| Request

    classDef mw fill:#f3e5f5,stroke:#7b1fa2,stroke-width:1px;
    class MW1,MW2,MW3,MW4,MW5 mw;
```

---

### Environment & Execution Flow

```mermaid
flowchart TD
    START([Start]) --> CLONE[git clone repo]
    CLONE --> UV_VENV[uv venv]
    UV_VENV --> UV_SYNC[uv sync / uv pip install]
    UV_SYNC --> ENV[cp .env.example .env<br/>Edit with API keys]
    
    ENV --> CHECK{Keys valid?}
    CHECK -->|No| FIX[Fix keys in .env]
    FIX --> CHECK
    CHECK -->|Yes| JUPYTER[uv run jupyter lab]
    
    JUPYTER --> RUN[Kernel → Restart & Run All]
    RUN --> SAVE[Save notebook with outputs]
    SAVE --> COPY[Copy to portfolio/]
    COPY --> GIT[git add . && git commit && git push]
    GIT --> DONE([Portfolio Updated])
    
    classDef action fill:#e8f5e9,stroke:#2e7d32;
    class CLONE,UV_VENV,UV_SYNC,ENV,JUPYTER,RUN,SAVE,COPY,GIT action;
    classDef decision fill:#fff3e0,stroke:#e65100;
    class CHECK decision;
```

---

## Quickstart

### Prerequisites
- Python **3.11+**
- **uv** (`pip install uv` or `curl -LsSf https://astral.sh/uv/install.sh | sh`)
- **Git**

### One-Command Setup

```bash
git clone https://github.com/Jasmine0987/langchain-portfolio.git
cd langchain-portfolio
uv venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
uv sync
cp .env.example .env  # Add your keys
uv run jupyter lab
```

### Required Environment Variables

| Variable | Required | Purpose | Source |
|----------|----------|---------|--------|
| `OPENROUTER_API_KEY` | ✅ Yes | Free LLM (all notebooks) | [openrouter.ai/keys](https://openrouter.ai/keys) |
| `TAVILY_API_KEY` | ✅ Yes | Web search | [tavily.com](https://tavily.com/) |
| `LANGSMITH_API_KEY` | Optional | Tracing (disabled) | [smith.langchain.com](https://smith.langchain.com/) |
| `OPENAI_API_KEY` | Optional | Bonus RAG only | [platform.openai.com](https://platform.openai.com/) |

> **Critical:** Set `LANGSMITH_TRACING=false` in `.env` to avoid 403 errors.

---

## Usage Patterns

### 1. Basic Agent with Memory (Module 1.2–1.3)

```python
from dotenv import load_dotenv
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver
from langchain.tools import tool
from tavily import TavilyClient

load_dotenv()

@tool
def web_search(query: str) -> dict:
    return TavilyClient().search(query)

agent = create_agent(
    model="openrouter:meta/muse-ember-1.1:free",
    tools=[web_search],
    checkpointer=InMemorySaver()
)

config = {"configurable": {"thread_id": "1"}}
response = agent.invoke(
    {"messages": [{"role": "user", "content": "Weather in Tokyo?"}]},
    config
)
print(response["messages"][-1].content)
```

### 2. MCP Tools (Module 2.1)

```python
from langchain_mcp_adapters.client import MultiServerMCPClient

# Local stdio server
client = MultiServerMCPClient({
    "local": {"transport": "stdio", "command": "python", "args": ["resources/2.1_mcp_server.py"]}
})

# Remote streamable_http (Kiwi.com)
client = MultiServerMCPClient({
    "travel": {"transport": "streamable_http", "url": "https://mcp.kiwi.com"}
})

tools = await client.get_tools()
```

### 3. Custom State + Command (Module 2.2)

```python
from langchain.agents import AgentState
from langgraph.types import Command
from langchain.tools import tool, ToolRuntime
from langchain.messages import ToolMessage

class CustomState(AgentState):
    favourite_colour: str

@tool
def update_colour(colour: str, runtime: ToolRuntime) -> Command:
    return Command(update={
        "favourite_colour": colour,
        "messages": [ToolMessage("Saved", tool_call_id=runtime.tool_call_id)]
    })
```

### 4. Multi-Agent Delegation (Module 2.3–2.4)

```python
# Subagents
travel_agent = create_agent(model="...", tools=flight_tools)
venue_agent = create_agent(model="...", tools=[web_search])

# Coordinator tools wrap subagents
@tool
async def search_flights(runtime: ToolRuntime) -> str:
    origin = runtime.state["origin"]
    dest = runtime.state["destination"]
    resp = await travel_agent.ainvoke({"messages": [HumanMessage(content=f"Flights {origin}→{dest}")]})
    return resp["messages"][-1].content

coordinator = create_agent(
    model="...",
    tools=[search_flights, search_venues, update_state],
    state_schema=WeddingState
)
```

### 5. HITL Approve/Reject/Edit (Module 3.3–3.5)

```python
agent = create_agent(
    model="...",
    tools=[read_email, send_email],
    state_schema=EmailState,
    middleware=[HumanInTheLoopMiddleware(
        interrupt_on={"send_email": True},
        description_prefix="Email requires approval"
    )]
)

# First invoke — interrupts
response = agent.invoke({"messages": [...], "email": "..."}, config)
# response["__interrupt__"] contains action_requests

# Resume with decision
from langgraph.types import Command
agent.invoke(Command(resume={"decisions": [{"type": "approve"}]}), config=config)
# Or reject: {"type": "reject", "message": "Reason"}
# Or edit: {"type": "edit", "edited_action": {"name": "send_email", "args": {"body": "New text"}}}
```

---

## Project Structure

```
langchain-portfolio/
├── .env.example
├── .gitignore
├── README.md
├── certificates/
│   ├── course-a-langchain-essentials.pdf
│   └── course-b-deep-agents.pdf
├── intro-to-langchain/          # Course A: 23 notebooks
│   ├── m1/                      # Module 1: Foundations (7)
│   │   ├── 1.1_foundational_models.ipynb
│   │   ├── 1.1_prompting.ipynb
│   │   ├── 1.2_tools.ipynb
│   │   ├── 1.2_web_search.ipynb
│   │   ├── 1.3_memory.ipynb
│   │   ├── 1.4_multimodal_messages.ipynb
│   │   └── 1.5_personal_chef.ipynb
│   ├── m2/                      # Module 2: Agents & State (9)
│   │   ├── 2.1_mcp.ipynb
│   │   ├── 2.1_travel_agent.ipynb
│   │   ├── 2.2_runtime_context.ipynb
│   │   ├── 2.2_state.ipynb
│   │   ├── 2.3_multi_agent.ipynb
│   │   ├── 2.4_wedding_planners.ipynb
│   │   ├── bonus_rag.ipynb
│   │   ├── bonus_sql.ipynb
│   │   └── resources/           # Chinook.db, 2.1_mcp_server.py
│   └── m3/                      # Module 3: Advanced Patterns (7)
│       ├── 3.2_managing_messages.ipynb
│       ├── 3.3_hitl.ipynb
│       ├── 3.4_dynamic_models.ipynb
│       ├── 3.4_dynamic_prompts.ipynb
│       ├── 3.4_dynamic_tools.ipynb
│       ├── 3.5_email_agent.ipynb
│       └── resources/           # acmecorp-employee-handbook.pdf
└── deep-agents/                 # Course B (future)
```

---

## Roadmap

- [x] **Course A Complete** — All 3 modules, 23 notebooks executed
- [x] Module 1: Foundational models, prompting, tools, web search, memory, multimodal, Personal Chef
- [x] Module 2: MCP (stdio + HTTP), runtime context, state, multi-agent, Wedding Planner
- [x] Module 3: Message management, HITL, dynamic models/prompts/tools, Email Agent
- [ ] **Course B: Deep Agents** — Modules 1–6
- [ ] CI/CD: GitHub Actions (lint + notebook execution test)
- [ ] Evaluation benchmarks (latency, tokens, success rates)
- [ ] Deploy Email Agent as LangGraph API endpoint

---

## Certifications

| Course | Certificate | Verification |
|--------|-------------|--------------|
| **Course A: Introduction to LangChain** | [`certificates/course-a-langchain-essentials.pdf`](certificates/course-a-langchain-essentials.pdf) | [LangChain Academy](https://academy.langchain.com/) |
| **Course B: Deep Agents** | [`certificates/course-b-deep-agents.pdf`](certificates/course-b-deep-agents.pdf) | [LangChain Academy](https://academy.langchain.com/) |

> **Upload location:** Place PDFs in `/certificates/` at repo root.

---

## License

MIT — see [LICENSE](LICENSE).