<div align="center">

# LangChain Learning Portfolio

**Complete hands-on implementation of LangChain Academy Course A (Introduction to LangChain) and Course B (Deep Agents) — 45+ executed labs demonstrating production-ready agent patterns, MCP integration, multi-agent orchestration, human-in-the-loop workflows, specialized deep agents (research, code, data, write), summarization, skills, and real-world capstone projects. All running on free-tier OpenRouter models.**

[![Course A Complete](https://img.shields.io/badge/Course%20A-Complete-brightgreen)]()
[![Course B Complete](https://img.shields.io/badge/Course%20B-Complete-brightgreen)]()
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue)]()
[![LangChain](https://img.shields.io/badge/LangChain-0.3%2B-1C3C3C?logo=langchain)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter%20Free%20Tier-orange)]()
[![GitHub](https://img.shields.io/badge/GitHub-Live-181717?logo=github)](https://github.com/Jasmine0987/langchain-portfolio)
[![Certificates](https://img.shields.io/badge/Certificates-Live-brightgreen)](https://github.com/Jasmine0987/langchain-portfolio/tree/main/certificates)

[Architecture](#-system-architecture) · [Quickstart](#-quickstart) · [Usage](#-usage-patterns) · [Certificates](#-certifications) · [Repository](https://github.com/Jasmine0987/langchain-portfolio)

</div>

---

## System Architecture

### Course A: Three Modules — Dependency Flow

<details open>
<summary><strong>📊 Course A: Three Modules — Dependency Flow</strong> (click to collapse)</summary>

```mermaid
flowchart TD
    subgraph M1[Module 1: Foundations]
        FM[1.1 Foundational Models\ninit_chat_model streaming]
        PR[1.1 Prompting\nFew-shot Structured Pydantic]
        TL[1.2 Tools\n@tool create_agent]
        WS[1.2 Web Search\nTavilyClient]
        MM[1.3 Memory\nInMemorySaver]
        ML[1.4 Multimodal\nImage URL base64 audio]
        PC[1.5 Personal Chef\nPersona search memory]
    end

    subgraph M2[Module 2: Agents State]
        MCP[2.1 MCP\nstdio streamable_http]
        RC[2.2 Runtime Context\nToolRuntime Context]
        ST[2.2 State\nAgentState Command]
        MA[2.3 Multi-Agent\nSubagent tool wrapping]
        WP[2.4 Wedding Planner\n4-agent coordinator]
        BR[Bonus RAG SQL]
    end

    subgraph M3[Module 3: Advanced Patterns]
        MG[3.2 Messages\nSummarization Trim Delete]
        HITL[3.3 HITL\nHumanInTheLoop Approve Reject Edit]
        DM[3.4 Dynamic Models\nwrap_model_call]
        DP[3.4 Dynamic Prompts\ndynamic_prompt]
        DT[3.4 Dynamic Tools\nState-gated access]
        EA[3.5 Email Agent\nAuth HITL Dynamic]
    end

    FM --> PR --> TL --> WS --> MM --> ML --> PC
    PC --> MCP --> RC --> ST --> MA --> WP
    WP --> MG --> HITL --> DM --> DP --> DT --> EA

    classDef capstone fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef core fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px;
    class PC,WP,EA capstone;
    class FM,PR,TL,WS,MM,ML,MCP,RC,ST,MA,MG,HITL,DM,DP,DT core;
```

</details>

---

### MCP Architecture: Dual Transport

<details open>
<summary><strong>🔌 MCP Architecture: Dual Transport</strong> (click to collapse)</summary>

```mermaid
flowchart LR
    subgraph Client[MultiServerMCPClient]
        CLIENT[Client Code]
    end

    subgraph Local[Local stdio Server]
        MCP_SERVER[FastMCP Server\n2.1_mcp_server.py]
        TOOLS_L[get_weather get_time search_docs]
        RESOURCES_L[resource config resource schema]
        PROMPTS_L[prompt weather prompt greeting]
    end

    subgraph Remote[Remote streamable_http]
        KIWI[Kiwi.com MCP\nhttps mcp.kiwi.com]
        FLIGHTS[search_flights get_airports get_airlines]
    end

    CLIENT -.->|stdio subprocess| MCP_SERVER
    CLIENT -.->|HTTPS streamable_http| KIWI
    MCP_SERVER --> TOOLS_L
    MCP_SERVER --> RESOURCES_L
    MCP_SERVER --> PROMPTS_L
    KIWI --> FLIGHTS

    classDef transport fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    class MCP_SERVER,KIWI transport;
```

</details>

---

### Wedding Planner: 4-Agent Coordinator Pattern

<details open>
<summary><strong>🤵 Wedding Planner: 4-Agent Coordinator Pattern</strong> (click to collapse)</summary>

```mermaid
sequenceDiagram
    participant User
    participant Coordinator
    participant State as WeddingState
    participant Travel as Travel Agent Kiwi MCP
    participant Venue as Venue Agent Tavily
    participant Playlist as Playlist Agent Chinook DB

    User->>Coordinator: London to Paris 100 guests jazz
    Coordinator->>State: update_state origin dest guests genre
    State-->>Coordinator: state updated
    
    Coordinator->>Travel: search_flights origin destination
    Travel->>Travel: MCP search_flights
    Travel-->>Coordinator: best flights
    
    Coordinator->>Venue: search_venues destination guests
    Venue->>Venue: web_search max 12 calls
    Venue-->>Coordinator: top venues
    
    Coordinator->>Playlist: suggest_playlist genre
    Playlist->>Playlist: query_playlist_db
    Playlist-->>Coordinator: curated playlist
    
    Coordinator->>User: Coordinated wedding plan
```

</details>

---

### HITL: Interrupt to Resume Cycle

<details open>
<summary><strong>🛑 HITL: Interrupt to Resume Cycle</strong> (click to collapse)</summary>

```mermaid
stateDiagram
    [*] --> AgentRunning : agent.invoke
    AgentRunning --> ToolCall : Model calls send_email
    ToolCall --> Interrupted : HumanInTheLoopMiddleware interrupt_on send_email
    Interrupted --> HumanReview : __interrupt__ returned action_requests
    
    HumanReview --> Approved : User clicks Approve
    HumanReview --> Rejected : User clicks Reject
    HumanReview --> Edited : User clicks Edit
    
    Approved --> ToolExec : Tool executes original args
    Rejected --> AgentResume : Agent receives rejection
    Edited --> ToolExec : Tool executes edited args
    
    ToolExec --> AgentResume : ToolMessage added to state
    AgentResume --> AgentRunning : Continue graph
    AgentRunning --> [*] : Final response
```

</details>

---

### State Management: Command Pattern

<details open>
<summary><strong>💾 State Management: Command Pattern</strong> (click to collapse)</summary>

```mermaid
flowchart TD
    subgraph Tool[Tool Function]
        INPUT[Tool Args Runtime]
        CHECK{Check runtime.state}
        UPDATE[Command update key value messages ToolMessage]
    end

    subgraph Graph[LangGraph Engine]
        RECEIVE[Receive Command]
        MERGE[Merge into State]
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

</details>

---

### Dynamic Middleware Chain

<details open>
<summary><strong>⚙️ Dynamic Middleware Chain</strong> (click to collapse)</summary>

```mermaid
flowchart LR
    subgraph Request[ModelRequest]
        MSG[messages]
        TOOLS[tools]
        SYS[system_message]
        STATE[state]
    end

    subgraph Chain[Middleware Chain]
        MW1[Summarization tokens 100 keep 1]
        MW2[HITL interrupt send_email]
        MW3[wrap_model_call state_based_model]
        MW4[dynamic_prompt inject_context]
        MW5[dynamic_tools filter_by_state]
    end

    subgraph Handler[Model Handler]
        EXEC[Execute LLM Call]
    end

    Request --> MW1 --> MW2 --> MW3 --> MW4 --> MW5 --> Handler
    Handler -->|ModelResponse| Request

    classDef mw fill:#f3e5f5,stroke:#7b1fa2,stroke-width:1px;
    class MW1,MW2,MW3,MW4,MW5 mw;
```

</details>

---

### Environment & Execution Flow

<details open>
<summary><strong>🚀 Environment & Execution Flow</strong> (click to collapse)</summary>

```mermaid
flowchart TD
    START([Start]) --> CLONE[git clone repo]
    CLONE --> UV_VENV[uv venv]
    UV_VENV --> UV_SYNC[uv sync pip install]
    UV_SYNC --> ENV[cp env example env Edit keys]
    
    ENV --> CHECK{Keys valid}
    CHECK -->|No| FIX[Fix keys in env]
    FIX --> CHECK
    CHECK -->|Yes| JUPYTER[uv run jupyter lab]
    
    JUPYTER --> RUN[Kernel Restart Run All]
    RUN --> SAVE[Save notebook outputs]
    SAVE --> COPY[Copy to portfolio]
    COPY --> GIT[git add commit push]
    GIT --> DONE([Portfolio Updated])
    
    classDef action fill:#e8f5e9,stroke:#2e7d32;
    class CLONE,UV_VENV,UV_SYNC,ENV,JUPYTER,RUN,SAVE,COPY,GIT action;
    classDef decision fill:#fff3e0,stroke:#e65100;
    class CHECK decision;
```

</details>

---

### Course B: Deep Agents — Six Modules

<details open>
<summary><strong>🧠 Course B: Deep Agents — Six Modules</strong> (click to collapse)</summary>

```mermaid
flowchart TD
    subgraph M1[Module 1: Core Deep Agents]
        SD[1.2 Scratch Agent\ncreate_deep_agent]
        FT[1.3 Files Tool\nread/write/list/glob]
        SA[1.4 Subagents\nAgent delegation]
        PL[1.5 Planning\nTask decomposition]
        MC[1.6 MCP Integration\nLocal + Remote]
        MM[1.7 Memory\nInMemorySaver threads]
        HIT[1.8 HITL\nApprove/Reject/Edit]
    end

    subgraph M2[Module 2: Specialized Agents]
        RS[2.2 Research Agent\nWeb search synthesis]
        CA[2.3 Code Agent\nSandbox execution]
        DA[2.4 Data Agent\nSQL + CodeInterpreter]
        WA[2.5 Write Agent\nSkills + File ops]
        EV[2.6 Eval Agent\nAutomated evaluation]
        IA[2.7 Interpreter Agent\nQuickJS REPL]
    end

    subgraph M3[Module 3: Advanced Patterns]
        SUM[3.1 Summarization\nConversation compression]
        SKL[3.2 Skills\nReference docs + prompts]
        MEM[3.3 Memory Agent\nLong-term persistence]
    end

    subgraph M4[Module 4: Real-World Agents]
        NL[4.2 Newsletter Agent\nResearch write publish]
        MN[4.3 Manuscript Agent\nLong-form generation]
    end

    subgraph M5[Module 5: Production Patterns]
        AS[5.1 Async Lab\nConcurrent execution]
        SA2[5.2 Sales Assistant\nCRM integration]
    end

    subgraph M6[Module 6: Capstone]
        DV[6.1 DVD Rental\nFull-stack analyst]
    end

    SD --> FT --> SA --> PL --> MC --> MM --> HIT
    HIT --> RS --> CA --> DA --> WA --> EV --> IA
    IA --> SUM --> SKL --> MEM
    MEM --> NL --> MN
    MN --> AS --> SA2
    SA2 --> DV

    classDef capstone fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef core fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px;
    class DV capstone;
    class SD,FT,SA,PL,MC,MM,HIT,RS,CA,DA,WA,EV,IA,SUM,SKL,MEM,NL,MN,AS,SA2 core;
```

</details>

---

### Deep Agent Architecture: Files + Subagents + Planning

<details open>
<summary><strong>📁 Deep Agent Architecture: Files + Subagents + Planning</strong> (click to collapse)</summary>

```mermaid
flowchart TB
    subgraph Agent[Deep Agent]
        MODEL[LLM Model\nnvidia/nemotron-3-nano]
        PLANNER[Planner\nTask decomposition]
        FS[Filesystem Tools\nread write list glob]
        SUB[Subagent Tools\nresearch code data write]
    end

    subgraph Memory[Memory Layer]
        CHECKPOINT[InMemorySaver\nThread persistence]
        SUMMARY[SummarizationMiddleware\nToken compression]
    end

    subgraph HITL[Human-in-the-Loop]
        INTERRUPT[Interrupt on\npost_tweet send_email]
        DECISION[Approve Reject Edit]
        RESUME[Command resume\nContinue execution]
    end

    subgraph MCP[MCP Integration]
        LOCAL[Local stdio\nDice server]
        REMOTE[Remote HTTP\nKiwi.com flights]
    end

    MODEL --> PLANNER
    PLANNER --> FS
    PLANNER --> SUB
    FS --> CHECKPOINT
    SUB --> CHECKPOINT
    CHECKPOINT --> SUMMARY
    SUMMARY --> MODEL
    MODEL --> INTERRUPT
    INTERRUPT --> DECISION
    DECISION --> RESUME
    RESUME --> MODEL
    PLANNER -.-> LOCAL
    PLANNER -.-> REMOTE

    classDef agent fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef memory fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px;
    classDef hitl fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    classDef mcp fill:#f3e5f5,stroke:#7b1fa2,stroke-width:1px;
    class MODEL,PLANNER,FS,SUB agent;
    class CHECKPOINT,SUMMARY memory;
    class INTERRUPT,DECISION,RESUME hitl;
    class LOCAL,REMOTE mcp;
```

</details>

---

### Module 2: Specialized Agent Patterns

<details open>
<summary><strong>🔬 Module 2: Specialized Agent Patterns</strong> (click to collapse)</summary>

```mermaid
flowchart LR
    subgraph Research[Research Agent]
        R1[Web search\nTavily API]
        R2[Synthesis\nMulti-source]
        R3[Citation tracking\nSource attribution]
    end

    subgraph Code[Code Agent]
        C1[Sandbox exec\nLangSmith boxes]
        C2[REPL\nQuickJS runtime]
        C3[Test generation\nPytest unittest]
    end

    subgraph Data[Data Agent]
        D1[SQL query\nChinook DB]
        D2[CodeInterpreter\nPandas analysis]
        D3[Visualization\nMatplotlib charts]
    end

    subgraph Write[Write Agent]
        W1[Skills system\nReference docs]
        W2[File operations\nread/write/list]
        W3[Template render\nJinja2 style]
    end

    subgraph Eval[Eval Agent]
        E1[Auto evaluation\nLLM-as-judge]
        E2[Metric tracking\nPass/fail rates]
    end

    R1 --> R2 --> R3
    C1 --> C2 --> C3
    D1 --> D2 --> D3
    W1 --> W2 --> W3
    E1 --> E2

    classDef pattern fill:#e3f2fd,stroke:#1565c0,stroke-width:1px;
    class R1,R2,R3,C1,C2,C3,D1,D2,D3,W1,W2,W3,E1,E2 pattern;
```

</details>

---

### Module 4-6: Real-World & Capstone

<details open>
<summary><strong>🌍 Module 4-6: Real-World Agents & Capstone</strong> (click to collapse)</summary>

```mermaid
flowchart TD
    subgraph Newsletter[4.2 Newsletter Agent]
        N1[Research topic\nWeb search]
        N2[Draft sections\nWrite agent]
        N3[Review edit\nIterate]
        N4[Publish\nFile output]
    end

    subgraph Manuscript[4.3 Manuscript Agent]
        M1[Outline\nPlanning]
        M2[Write chapters\nSubagents]
        M3[Consolidate\nMerge]
        M4[Final review\nQuality check]
    end

    subgraph Async[5.1 Async Lab]
        A1[Concurrent tasks\nasyncio.gather]
        A2[Rate limiting\nSemaphore]
        A3[Progress tracking\nCallbacks]
    end

    subgraph Sales[5.2 Sales Assistant]
        S1[CRM data\nQuery leads]
        S2[Enrichment\nWeb search]
        S3[Outreach draft\nTemplate]
        S4[Schedule\nCalendar]
    end

    subgraph Capstone[6.1 DVD Rental Analyst]
        CAP1[Schema explore\nPostgreSQL]
        CAP2[Business queries\nRevenue retention]
        CAP3[Insights gen\nLLM analysis]
        CAP4[Report output\nMarkdown]
    end

    N1 --> N2 --> N3 --> N4
    M1 --> M2 --> M3 --> M4
    A1 --> A2 --> A3
    S1 --> S2 --> S3 --> S4
    CAP1 --> CAP2 --> CAP3 --> CAP4

    classDef module fill:#e3f2fd,stroke:#1565c0,stroke-width:1px;
    classDef capstone fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    class N1,N2,N3,N4,M1,M2,M3,M4,A1,A2,A3,S1,S2,S3,S4 module;
    class CAP1,CAP2,CAP3,CAP4 capstone;
```

</details>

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
    resp = await travel_agent.ainvoke({"messages": [HumanMessage(content=f"Flights {origin} to {dest}")]})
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

### 6. Deep Agent with Files + Subagents (Course B Module 1)

```python
from deepagents import create_deep_agent
from models import model

# Built-in: files, subagents (research, code, data, write), planning
agent = create_deep_agent(
    model=model,
    tools=[],  # Uses built-in filesystem + subagent tools
    instructions="You are a deep research agent. Use subagents for complex tasks."
)

config = {"configurable": {"thread_id": "research-1"}}
result = agent.invoke(
    {"messages": [{"role": "user", "content": "Research quantum computing applications"}]},
    config
)
print(result["messages"][-1].content)
```

### 7. Specialized Agents (Course B Module 2)

```python
from deepagents import create_deep_agent
from deepagents.sub_agents import research_agent, code_agent, data_agent
from models import model, strong_model

# Subagents with specific capabilities
research = create_deep_agent(model=model, tools=[web_search], sub_agents=[research_agent])
code = create_deep_agent(model=strong_model, tools=[], sub_agents=[code_agent])  # Sandbox
data = create_deep_agent(model=model, tools=[query_chinook], sub_agents=[data_agent])  # SQL + Python

# Eval agent for automated testing
eval_agent = create_deep_agent(model=model, sub_agents=[eval_agent])

# Coordinator orchestrates subagents
coordinator = create_deep_agent(
    model=model,
    sub_agents=[research, code, data],
    instructions="Delegate to appropriate subagent based on task type."
)
```

### 8. Summarization + Skills + Memory (Course B Module 3)

```python
from deepagents import create_deep_agent
from deepagents.middleware import SummarizationMiddleware
from models import model

# Summarization middleware compresses long conversations
agent = create_deep_agent(
    model=model,
    middleware=[
        SummarizationMiddleware(
            token_limit=8000,
            keep_last=5,
            model=model
        )
    ]
)

# Skills: reusable reference docs + prompts
from deepagents.skills import Skill
coding_skill = Skill(
    name="python-best-practices",
    description="Python coding standards",
    reference="...",
    prompt="Follow PEP 8..."
)

agent_with_skill = create_deep_agent(
    model=model,
    skills=[coding_skill]
)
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
└── deep-agents/                 # Course B: Deep Agents (6 modules)
    ├── m1/                      # Module 1: Core Deep Agents
    │   ├── m1.2_scratch_agent.py
    │   ├── m1.4_homework_filled.py
    │   ├── m1.5_homework_filled.py
    │   ├── m1.6_homework_filled.py
    │   ├── m1.7_homework_filled.py
    │   ├── m1.8_homework_filled.py
    │   └── chinook.db
    ├── m2/                      # Module 2: Specialized Agents
    │   ├── m2.2_agent.py
    │   ├── m2.2_homework_filled.py
    │   ├── m2.3_sales_agent.py
    │   ├── m2.3_sandbox_agent.py
    │   ├── m2.4_eval_agent.py
    │   ├── m2.4_interpreter_agent.py
    │   ├── m2.4_homework_filled.py
    │   └── chinook.db
    ├── m3/                      # Module 3: Advanced Patterns
    │   ├── m3.1_summarization.py
    │   ├── m3.1_homework_filled.py
    │   ├── m3.2_scratch_agent_skills.py
    │   ├── m3.2_homework_filled.py
    │   ├── m3.3_memory_agent.py
    │   ├── m3.3_homework_filled.py
    │   └── skills/
    ├── m4/                      # Module 4: Real-World Agents
    │   ├── m4_2_newsletter_agent.py
    │   ├── m4_3_manuscript_agent.py
    │   ├── m4.2_run_newsletter.py
    │   ├── m4.3_run_manuscript.py
    │   └── homework/
    ├── m5/                      # Module 5: Production Patterns
    │   ├── async_lab/
    │   ├── hello/
    │   ├── homework/
    │   ├── homework_filled/
    │   └── sales_assistant/
    └── m6/                      # Module 6: Capstone
        └── dvd_rental_analyst/
```

---

## Roadmap

- [x] **Course A Complete** — All 3 modules, 23 notebooks executed
- [x] Module 1: Foundational models, prompting, tools, web search, memory, multimodal, Personal Chef
- [x] Module 2: MCP (stdio + HTTP), runtime context, state, multi-agent, Wedding Planner
- [x] Module 3: Message management, HITL, dynamic models/prompts/tools, Email Agent
- [x] **Course B: Deep Agents Complete** — Modules 1–6
- [x] Module 1: Files tool, subagents, planning, memory/checkpointers, HITL, MCP
- [x] Module 2: Research agent, code agent, data agent, write agent, eval, interpreter
- [x] Module 3: Summarization, skills, memory agent
- [x] Module 4: Newsletter agent, manuscript agent
- [x] Module 5: Sales assistant, async lab
- [x] Module 6: DVD rental analyst
- [ ] CI/CD: GitHub Actions (lint + notebook execution test)
- [ ] Evaluation benchmarks (latency, tokens, success rates)
- [ ] Deploy Email Agent as LangGraph API endpoint

---

## Certifications

| Course | Certificate | Verification | Status |
|--------|-------------|--------------|--------|
| **Course A: Introduction to LangChain** | [`certificates/course-a-langchain-essentials.pdf`](certificates/course-a-langchain-essentials.pdf) | [LangChain Academy](https://academy.langchain.com/) | ✅ Verified |
| **Course B: Deep Agents** | [`certificates/course-b-deep-agents.pdf`](certificates/course-b-deep-agents.pdf) | [LangChain Academy](https://academy.langchain.com/) | ✅ Verified |
| **Course C: Agents Eval** | [`certificates/course-c-agents-evals.pdf`](certificates/course-c-agents-evals.pdf) | [LangChain Academy](https://academy.langchain.com/) | ✅ Verified |

> **Certificates uploaded** to `/certificates/` at repo root and live on GitHub.
> **Verify**: Click "Verification" links → LangChain Academy → Certificates section.

---

## License

MIT — see [LICENSE](LICENSE).
