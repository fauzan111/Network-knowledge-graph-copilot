# Benchmark and design notes

The detail behind the [README](README.md): full results, error analysis, live fault tests and how the benchmark is kept fair.

## Results

All 146 questions; the model is `qwen3.5:9b` run locally; per-question records are in [`docs/eval/`](docs/eval/).
Accuracy is an exact match: the full set of entities, the right yes/no, or abstaining on an unanswerable
question. The **always-empty floor** is the score of a system that answers every question with nothing.

| Category (questions) | **Tool agent** | Text-to-Cypher | Text RAG | Always-empty floor |
|---|---|---|---|---|
| **Overall (146)** | **88%** | 47% | 52% | 13% |
| Lookup (16) | 75% | 69% | 75% | 0% |
| Path (16) | 75% | 56% | 69% | 0% |
| Reachability (22) | **100%** | 68% | 86% | 14% |
| Policy (15) | 60% | 67% | **80%** | 0% |
| **Blast radius (47)**: what breaks after a failure | **91%** | 13% | 13% | 34% |
| **Alarm root cause (20)** | **100%** | 40% | 30% | 0% |
| Unanswerable (10): must say "I don't know" | 100% | 100% | 100% | 0% |

| Cost per question | Tool agent | Text-to-Cypher | Text RAG |
|---|---|---|---|
| Latency p50 / p95 | 6.7 s / 21.9 s | 19.7 s / 129 s | 7.5 s / 19.8 s |
| LLM calls | 2.2 | 2.6 | 1.0 |
| Tokens | 8,152 | 5,502 | 2,571 |
| Hallucinated answers to unanswerable questions | 0 | 0 | 0 |
| Refused to answer an answerable question | 0 | 34 | 4 |

### What the numbers say

1. **On simple questions the three approaches are about even.** Lookups, paths and policies need one or
   two facts, and text RAG finds them in the fact sheets. RAG is actually best on policy questions.
2. **Multi-hop questions need graph structure and tools.** On failure and alarm questions (67 of the 146),
   the tool agent is right on 63, text-to-Cypher on 14, and text RAG on 7.
3. **Without tools, the systems do worse than answering "nothing".** On blast radius, text-to-Cypher and
   text RAG score 13%, below the 34% always-empty floor. They don't just miss failures: they report
   failures that do not happen. A graph snapshot cannot simulate a failure (OSPF reroutes around it),
   and neither can text retrieval.
4. **The reasoning lives in the tools, not in the model.** Run directly with no LLM, the agent's
   `blast_radius` and `correlate_alarms` tools agree with Batfish on 67/67 failure questions. The
   9B model's job is to pick the tool and its arguments, which it does correctly most of the time.
5. **Text-to-Cypher gives up too easily.** It refused 34 answerable questions, mostly after its queries
   returned empty results. The 9B model often writes Cypher that is valid but answers a different question.

### Where the tool agent still fails (18 of 146)

| Cause | Questions | Example |
|---|---|---|
| Right answer in the prose, structured answer left empty | 5 | "db1 is listening on TCP ports 22 and 5432", with `entities: []` |
| Wrong failure model chosen by the LLM | 4 | read "dc loses both uplinks" as "dc fails", so web1 → db1 (both behind dc) counted as broken |
| Tool gaps | 4 | `paths` cannot take a failure ("if core1 fails, which routers...?"); a long tool result was cut off before the model saw all 12 flows |
| Wrong query, or an ambiguous question | 5 | a count returned as a list of names; business-service ids confused with flows |

These are reported as measured. The tool gaps (failure-aware `paths`, no truncation of entity lists) are
the planned v2 fixes; any re-run after them will be reported separately, not merged into these numbers.

## The app and live incidents

`make app` opens a Streamlit copilot with four tabs:

| Tab | What it does |
|---|---|
| **Ask the copilot** | pick a system, ask a question; shows the answer, the entities, and the tool trace, Cypher query or retrieved documents behind it, with latency and tokens |
| **Live incident** | breaks something in the running network lab, collects the alarms it raises, asks the agent for the root cause, compares it with what was injected, and restores the network |
| **Benchmark results** | the table above as a chart, and a browser for every question's answer from every system |
| **Network** | the topology, zones, business services and policies, and graph counts from Neo4j |

[`netkg.live`](src/netkg/live.py) injects three kinds of fault into the Containerlab network: a router
goes silent (interfaces down, FRR stopped), a router-router link goes down, or a host firewall blocks a
business service. It then collects real alarms by polling the routers: interface state, OSPF neighbours
from FRR, and probes of every business service from its source host. A dead router raises nothing, as a
real dead box would. Restoring brings back the exact baseline: interfaces, every OSPF adjacency Full, and
every business service working. If the process dies mid-fault, a state file lets `restore_all()` finish
the job.

| Injected fault | Alarms collected | Root cause found (tools, no LLM) |
|---|---|---|
| router `core1` down | 8: interface-down and ospf-neighbor-down on its 4 neighbours | `core1` |
| link `core1-dc` down | 4: both alarms on both ends | `core1:eth4 <-> dc:eth1` |
| firewall on web1 blocks 443 | 1: service-probe-failed on web1 (HQ web access) | `web1` |

The lab tests run six such cycles (inject, collect, correlate, restore, check against the baseline). With
the LLM in the loop, the agent named the exact failed link in every live run so far
(`core1-dc` and `core2-hq`, the one in the demo).

## How the benchmark is kept honest

- **Ground truth from Batfish:** bidirectional traceroutes for every host pair and service, and forked
  snapshots for every failure scenario (single and double router failures, link failures, both uplinks of a
  router). The copilot's graph is never used to grade itself.
- **No leakage:** the systems never read `questions.jsonl`, never import the benchmark code, and never
  call Batfish at question time. An independent reviewer agent checked imports, data paths and prompts.
- **No worked solutions in the prompts:** example queries use `$parameters` instead of real router or host
  names. [`tests/test_contamination.py`](tests/test_contamination.py) fails if any example hard-codes a
  network element, or if any link or flow string in the code equals a benchmark answer.
- **Same knowledge for every system:** one shared description of the network goes into all three prompts
  (names, ECMP, gateways, firewall rule order, alarm semantics).
- **Strict scoring:** a crash or an unreadable reply is always wrong, including on questions whose correct
  answer is empty. Numbers given only in prose count only if the text states exactly one number.
- **Read-only by construction:** model-written Cypher goes through a single-pass guard (string literals and
  comments cannot hide a write clause) and then runs in a read transaction with a server-side timeout.

## Layout

```
src/netkg/
  facts.py      network + Batfish -> facts.json        graph.py     facts -> Neo4j, schema text
  bench.py      146 questions with Batfish ground truth
  copilot.py    shared Answer contract, local LLM with usage accounting, shared domain notes
  readonly.py   read-only Cypher guard + executor
  rag_text.py   text RAG                                text2cypher.py   text-to-Cypher
  tools.py      typed network tools                     agent.py         LangGraph tool agent
  evaluate.py   scoring and report
  live.py       fault injection + alarm collection on the lab   app_helpers.py   app data and formatting
streamlit_app.py   the copilot UI
scripts/      record_demo.py (demo GIF from the real app)
data/         facts.json, questions.jsonl
runbooks/     8 operations runbooks (text RAG corpus)
docs/         eval/ (per-question results and summary), media/demo.gif
```

## Related work

- Microsoft GraphRAG (Edge et al., *From Local to Global: A Graph RAG Approach to Query-Focused
  Summarization*, 2024), and Neo4j's text-to-Cypher work: graph-grounded retrieval for LLMs.
- Batfish (Fogel et al., NSDI 2015): configuration analysis that provides the ground truth here.
- IRTF NMRG, *Network Digital Twin: Concepts and Reference Architecture*: the graph plus the lab act as a
  queryable twin of the network.
