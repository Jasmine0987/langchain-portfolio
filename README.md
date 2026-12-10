<div align="center">

# LangChain Learning Portfolio

**Hands-on LangChain Academy coursework:** 23 executed notebooks covering agents, MCP, multi-agent workflows, state, and human-in-the-loop patterns.

[![Course A Complete](https://img.shields.io/badge/Course%20A-Complete-brightgreen)]()
[![Course B In Progress](https://img.shields.io/badge/Course%20B-In%20Progress-yellow)]()
[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue)]()
[![LangChain](https://img.shields.io/badge/LangChain-0.3%2B-1C3C3C?logo=langchain)]()

[Architecture](#system-architecture) · [Quickstart](#quickstart) · [Notebooks](#notebooks) · [Certificates](#certifications)

</div>

> **Diagrams are static SVG images stored in this repository**, rather than Mermaid code blocks. They should display as images in the GitHub README and do not depend on Mermaid rendering support. If an image does not appear, open its linked SVG directly.

## System Architecture

### Course A: Module Dependency Flow

![Course A module dependency flow](docs/diagrams/course-a-modules.svg)

### MCP: Dual Transport

![MCP dual transport architecture](docs/diagrams/mcp-dual-transport.svg)

### Wedding Planner: Multi-Agent Coordination

![Wedding Planner multi-agent coordination](docs/diagrams/wedding-planner.svg)

### Human-in-the-Loop: Interrupt and Resume

![Human-in-the-loop interrupt and resume cycle](docs/diagrams/hitl-cycle.svg)

### State Management: Command Pattern

![State management command pattern](docs/diagrams/command-pattern.svg)

### Dynamic Middleware Chain

![Dynamic middleware chain](docs/diagrams/middleware-chain.svg)

### Environment and Execution Flow

![Environment and execution flow](docs/diagrams/environment-flow.svg)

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
