<div align="center">

# LangChain Learning Portfolio

**Hands-on LangChain Academy coursework:** 23 executed notebooks covering agents, MCP, multi-agent workflows, state, and human-in-the-loop patterns.

[![Course A Complete](https://img.shields.io/badge/Course%20A-Complete-brightgreen)]()
[![Course B In Progress](https://img.shields.io/badge/Course%20B-In%20Progress-yellow)]()
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue)]()
[![LangChain](https://img.shields.io/badge/LangChain-0.3%2B-1C3C3C?logo=langchain)]()

[Architecture](#system-architecture) · [Quickstart](#quickstart) · [Notebooks](#notebooks) · [Certificates](#certifications)

</div>

> **Diagram rendering:** The diagrams below use GitHub-native Mermaid blocks. Open this README on GitHub (not the raw file view) to see them rendered as rich diagrams. They are kept outside HTML `<details>` containers for reliable rendering.

## System Architecture

### Course A: Module Dependency Flow

```mermaid
flowchart TD
    subgraph M1["Module 1: Foundations"]
        FM["Foundational models<br/>Prompting<br/>Tools and web search<br/>Memory and multimodal<br/>Personal Chef"]
    end
    subgraph M2["Module 2: Agents and State"]
        MCP["MCP<br/>Runtime context and state<br/>Multi-agent workflows<br/>Wedding Planner"]
    end
    subgraph M3["Module 3: Advanced Patterns"]
        ADV["Message management<br/>Human-in-the-loop<br/>Dynamic models, prompts, and tools<br/>Email Agent"]
    end
    FM --> MCP --> ADV
```

### MCP: Dual Transport

```mermaid
flowchart LR
    Client["MultiServerMCPClient"]
    Local["Local server<br/>stdio transport<br/>Tools, resources, prompts"]
    Remote["Kiwi.com MCP<br/>streamable HTTP<br/>Flight search tools"]
    Client -->|"stdio"| Local
    Client -->|"HTTPS"| Remote
```

### Wedding Planner: Multi-Agent Coordination

```mermaid
sequenceDiagram
    actor User
    participant Coordinator
    participant Travel as Travel Agent
    participant Venue as Venue Agent
    participant Playlist as Playlist Agent
    User->>Coordinator: Share destination and preferences
    Coordinator->>Travel: Find flights
    Travel-->>Coordinator: Flight options
    Coordinator->>Venue: Find venues
    Venue-->>Coordinator: Venue options
    Coordinator->>Playlist: Build a playlist
    Playlist-->>Coordinator: Playlist recommendations
    Coordinator-->>User: Coordinated wedding plan
```

### Human-in-the-Loop: Interrupt and Resume

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Review: Tool call needs approval
    Review --> Approved: Approve
    Review --> Rejected: Reject
    Review --> Edited: Edit request
    Approved --> Resume: Execute approved action
    Edited --> Resume: Execute edited action
    Rejected --> Resume: Return rejection to agent
    Resume --> Running: Continue graph
    Running --> [*]: Final response
```

### State Management: Command Pattern

```mermaid
flowchart LR
    Args["Tool arguments and runtime"] --> Check["Check current state"]
    Check --> Command["Return Command with updates"]
    Command --> Merge["LangGraph merges updates"]
    Merge --> Next["Continue to next node"]
```

### Dynamic Middleware Chain

```mermaid
flowchart LR
    Request["Model request"] --> Summarize["Summarization"]
    Summarize --> Approval["Human approval"]
    Approval --> Model["Dynamic model"]
    Model --> Prompt["Dynamic prompt"]
    Prompt --> Tools["State-filtered tools"]
    Tools --> LLM["Model handler"]
    LLM --> Response["Model response"]
```

### Environment and Execution Flow

```mermaid
flowchart TD
    Clone["Clone repository"] --> Setup["Create environment and install dependencies"]
    Setup --> Keys["Configure API keys"]
    Keys --> Jupyter["Start Jupyter Lab"]
    Jupyter --> Run["Run notebooks"]
    Run --> Save["Save notebook outputs"]
    Save --> Commit["Commit portfolio updates"]
```

## Quickstart

### Prerequisites

- Python **3.11+**
- [uv](https://docs.astral.sh/uv/)
- Git

### Setup

```bash
git clone https://github.com/Jasmine0987/langchain-portfolio.git
cd langchain-portfolio
uv venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
uv sync
cp .env.example .env  # Add your API keys
uv run jupyter lab
```

### Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `OPENROUTER_API_KEY` | Yes | LLM access for notebooks |
| `TAVILY_API_KEY` | Yes | Web search |
| `LANGSMITH_API_KEY` | Optional | Tracing |
| `OPENAI_API_KEY` | Optional | Bonus RAG notebook |

Set `LANGSMITH_TRACING=false` in `.env` if tracing is not configured.

## Notebooks

Course A notebooks are in [`intro-to-langchain/`](intro-to-langchain/), organized by module:

- **Module 1 — Foundations:** models, prompting, tools, web search, memory, multimodal messages, and Personal Chef.
- **Module 2 — Agents and State:** MCP, runtime context, state, multi-agent delegation, Wedding Planner, and bonus RAG/SQL.
- **Module 3 — Advanced Patterns:** message management, HITL, dynamic models/prompts/tools, and Email Agent.

For notebook charts and other rich outputs, open the `.ipynb` files on GitHub or run them in Jupyter Lab. Save the notebook after execution so output cells are included in the repository.

## Certifications

| Course | Certificate |
|---|---|
| **Course A: Introduction to LangChain** | [`certificates/course-a-langchain-essentials.pdf`](certificates/course-a-langchain-essentials.pdf) |
| **Course B: Deep Agents** | [`certificates/course-b-deep-agents.pdf`](certificates/course-b-deep-agents.pdf) |

## Roadmap

- [x] Course A: all three modules and 23 notebooks
- [ ] Course B: Deep Agents
- [ ] CI/CD, evaluation benchmarks, and Email Agent deployment

## License

MIT — see [LICENSE](LICENSE).
