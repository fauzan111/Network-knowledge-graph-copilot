# Network Knowledge-Graph Copilot

**Ask "what breaks if this router fails?" and get an answer that has been graded. The agent is right on 88% of 146 questions; plain RAG manages 52%.**

![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Local LLM](https://img.shields.io/badge/LLM-local%2C_no_paid_API-2E7D32)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

![A link is broken in a live network, the copilot reads the alarms, names the failed link, and the network is restored](docs/media/demo.gif)

*A real run on a laptop. A link is broken in a live test network, the agent reads the four alarms and names the exact link that failed.*

## Results

Three systems answered the same 146 questions with the same local 9B model. Answers were graded against [Batfish](https://github.com/batfish/batfish), a network analysis tool, never against the copilot's own data.

| | **Tool agent** | Text-to-Cypher | Text RAG |
|---|---|---|---|
| **All questions (146)** | **88%** | 47% | 52% |
| What breaks after a failure? (47) | **91%** | 13% | 13% |
| Which fault caused these alarms? (20) | **100%** | 40% | 30% |
| Policy questions (15) | 60% | 67% | **80%** |

**What I learned:** on simple lookups the three are close, and RAG wins on policy questions. Questions about failures are different, because the network reroutes around faults, and neither text search nor a graph query can simulate that. The agent can, because it calls tools that do. The LLM's job is to pick the right tool.

[Full results, all 18 wrong answers explained, and how the benchmark is kept fair →](BENCHMARK.md)

## Key features

- **LangGraph agent with typed tools** for paths, reachability, failure impact and alarm correlation.
- **Neo4j knowledge graph** of routers, links, firewall rules and business services, which also stores the vectors for RAG.
- **Live fault testing.** Break a router, link or firewall in a running lab and watch the agent find it.
- **Read-only by design.** Cypher written by the model passes a guard and runs in a read-only transaction.
- **It says "I don't know".** It declined all 10 unanswerable questions and made up nothing.

## How it works

```mermaid
flowchart LR
    Q[Question] --> A[LangGraph agent<br/>local 9B LLM]
    A <--> T[Typed tools<br/>paths · failures · alarms]
    T <--> G[(Neo4j<br/>knowledge graph)]
    A --> R[Answer + evidence]
    B[Batfish<br/>ground truth] -.grades.-> R
```

## Tech stack

**Agent:** LangGraph, LangChain, Ollama (`qwen3.5:9b`) · **Data:** Neo4j, Cypher, NetworkX, Pydantic · **Evaluation:** Batfish, pytest · **Network lab:** Containerlab, FRRouting · **App:** Streamlit, Docker

## Setup

You need Docker, [uv](https://docs.astral.sh/uv/) and [Ollama](https://ollama.com), with about 7 GB of memory free for the model.

This project reuses the network from my [change assistant](https://github.com/fauzan111/AI-network-change-assistant-with-pre-deployment-verification), so clone both side by side. **Keep the folder name in quotes exactly as written**, because the install looks for it.

```bash
git clone https://github.com/fauzan111/AI-network-change-assistant-with-pre-deployment-verification.git "AI network-change assistant with pre-deployment verification"
git clone https://github.com/fauzan111/Network-knowledge-graph-copilot.git
cd Network-knowledge-graph-copilot

cp .env.example .env        # then set NEO4J_PASSWORD
make setup models up        # environment, local models, Neo4j
.venv/bin/python -m netkg.graph            # load the network into Neo4j
.venv/bin/python -m netkg.rag_text index   # index the documents for text RAG
```

Ask a question, or open the app at http://localhost:8501:

```bash
.venv/bin/python -m netkg.agent "What breaks if core2 fails?"
make app
```

**Check the results yourself:**

```bash
make test                # 172 tests; those needing Neo4j, Ollama or the lab skip if it isn't running
make eval SYSTEM=agent   # rerun the benchmark
make report
```

The **Live incident** tab also needs the change assistant's lab running (`make lab-up` in that folder).

## Limits

- One small network (6 routers, 6 hosts) and one local model. The comparison between the three approaches matters more than the absolute scores.
- The agent still gets 18 of 146 wrong. Four of those come from gaps in its tools.
- Live alarms come from polling the lab. A production version would read syslog or gNMI streams.

## Roadmap

- [x] Knowledge graph, three systems, 146-question benchmark, live fault tests
- [ ] Let the path tool answer "what if this router is down?"
- [ ] Stop long tool results being cut off
- [ ] Repeat the benchmark with a second local model
- [ ] Install without the second repository

## License

[MIT](LICENSE)
