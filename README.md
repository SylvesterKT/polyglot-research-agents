# Polyglot Research Agents

![Python](https://img.shields.io/badge/Python-3.11-blue) ![LangChain](https://img.shields.io/badge/LangChain-0.2-green) ![OpenAI](https://img.shields.io/badge/OpenAI-GPT4o-black) ![FastAPI](https://img.shields.io/badge/FastAPI-0.111-green) ![Redis](https://img.shields.io/badge/Redis-7-red) ![License](https://img.shields.io/badge/License-MIT-yellow)

> Autonomous multi-agent research system — discovers, reads, critiques, and synthesises academic papers using LLM-powered agents with persistent memory and tool use.

## Vision

Polyglot Research Agents is a production-grade autonomous research assistant that operates as a team of specialised AI agents. Each agent has a defined role: discovering relevant papers, extracting key findings, critiquing methodology, and synthesising conclusions across multiple sources.

Built for researchers who need to process large volumes of literature efficiently, with full audit trails and structured outputs.

## Agent Architecture

```
┌─────────────────────────────────────────────────┐
│              Orchestrator Agent                   │
│    (Plans tasks, assigns agents, merges results)   │
└───────┬─────────────┬─────────────┬──────────────┘
       │             │             │              │
┌──────▼────┐ ┌────▼────┐ ┌────▼────┐ ┌─────▼────┐
│ Discovery │ │ Reader  │ │ Critic  │ │Synthesis │
│  Agent    │ │  Agent  │ │  Agent  │ │  Agent   │
│           │ │         │ │         │ │          │
│ arXiv API │ │ PDF +   │ │ Method  │ │ Cross-   │
│ PubMed    │ │ Extract │ │ Quality │ │ paper    │
│ Semantic  │ │ Figures │ │ Bias    │ │ synthesis│
│ Scholar   │ │ Tables  │ │ Check   │ │ report   │
└───────────┘ └──────────┘ └──────────┘ └──────────┘
                    Shared Memory (Redis)
```

## Tech Stack

| Component | Technology |
|-----------|------------|
| Agent Framework | LangChain Agents, LangGraph |
| LLMs | GPT-4o, Claude 3.5 Sonnet (configurable) |
| Tools | arXiv API, PubMed, Semantic Scholar, PDF Parser |
| Memory | Redis (short-term), PostgreSQL (long-term) |
| API | FastAPI with WebSocket streaming |
| Vector Store | Chroma DB (paper embeddings) |
| Task Queue | Celery + Redis |
| Observability | LangSmith tracing |

## Key Capabilities

- **Autonomous paper discovery** — agents search arXiv, PubMed, and Semantic Scholar for relevant papers given a research question
- **Full-paper extraction** — downloads PDFs, extracts text, figures, tables, and citations
- **Methodology critique** — evaluates statistical rigour, sample sizes, bias risks, and reproducibility
- **Cross-paper synthesis** — generates structured literature reviews with evidence grading
- **Persistent memory** — agents remember previously processed papers and avoid redundant work
- **Streaming output** — real-time progress via WebSocket, with structured JSON outputs

## Project Structure

```
polyglot-research-agents/
├── agents/
│   ├── orchestrator.py      # Coordinates all agents
│   ├── discovery_agent.py   # Paper search and retrieval
│   ├── reader_agent.py      # PDF extraction and parsing
│   ├── critic_agent.py      # Methodology quality assessment
│   └── synthesis_agent.py   # Cross-paper synthesis
├── tools/
│   ├── arxiv_search.py
│   ├── pubmed_search.py
│   ├── pdf_extractor.py
│   └── vector_store.py
├── memory/
│   ├── redis_memory.py
│   └── paper_store.py
├── api/
│   ├── main.py
│   ├── routes/
│   │   ├── research.py
│   │   └── papers.py
│   └── websocket.py
├── tests/
├── requirements.txt
├── docker-compose.yml
└── README.md
```

## Example Usage

```python
from agents.orchestrator import ResearchOrchestrator

orchestrator = ResearchOrchestrator(
    topic="radiomic habitat analysis in glioblastoma",
    max_papers=20,
    critique_mode="rigorous"
)

result = await orchestrator.run()
print(result.synthesis)    # Structured literature review
print(result.evidence_map) # Paper-finding matrix
```

## API Endpoints

```
POST /api/v1/research/start        Start a research session
GET  /api/v1/research/{id}/status  Get agent status
GET  /api/v1/research/{id}/result  Get synthesis report
WS   /ws/research/{id}             Stream real-time updates
GET  /api/v1/papers/               List processed papers
```

## Quick Start

```bash
git clone https://github.com/SylvesterKT/polyglot-research-agents
cd polyglot-research-agents
cp .env.example .env  # Add OPENAI_API_KEY
docker-compose up --build
```

## Roadmap

- [x] Multi-agent orchestration with LangGraph
- [x] arXiv and PubMed search tools
- [x] PDF extraction and parsing
- [x] Redis-based agent memory
- [ ] PRISMA-compliant systematic review output
- [ ] Human-in-the-loop review step
- [ ] Citation network visualisation

## Resume Impact

Built an autonomous multi-agent research system using LangChain and LangGraph that coordinates specialised AI agents for paper discovery, critique, and synthesis — demonstrating production-grade agentic AI engineering.

## License

MIT © Sylvester KT
