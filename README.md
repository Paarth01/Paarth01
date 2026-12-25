<img src="assets/header.svg" alt="Paarth Agarwal — Software Engineer focused on backend systems, developer tools and applied ML. B.Tech CSE '27, Graphic Era University, Dehradun, India." width="100%">

<p>
  <a href="https://paarth01.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-paarth01.github.io-0ea5e9?style=flat-square"></a>
  <a href="https://www.linkedin.com/in/paarth-agl"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-paarth--agl-0ea5e9?style=flat-square"></a></p>

I'm a final-year B.Tech Computer Science student who builds **backend services and developer tools**: APIs, data pipelines and static-analysis tools, with the tests, CI and failure handling around them. Most of my work is in Python and TypeScript, and I use machine learning where it fits the problem.

**Looking for:** Software Engineering internships and Graduate Engineer Trainee / new-grad SDE roles (2027 graduate).

**Currently building:** [codebase-handover-assistant](https://github.com/Paarth01/codebase-handover-assistant), a VS Code extension that answers questions about an unfamiliar codebase and drops any claim whose `file:line` citation can't be verified at the indexed git commit.

## Featured projects

### [SlopGuard](https://github.com/Paarth01/slopguard)
**A security scanner for AI-generated code.** Checks every import against the live PyPI/npm registries to catch hallucinated packages, and runs 10 AST-based vulnerability rules. It ships as a CLI, a REST API with zip-bomb and SSRF protections, and a GitHub Action that comments on PRs.\
<sub>`Python` `FastAPI` `AST` `Docker` `GitHub Actions` · 112 tests · [live demo](https://slopguard-nhri.onrender.com/docs)</sub>

### [ShipIntel AI](https://github.com/Paarth01/shipintel-ai)
**Evidence-backed field extraction from shipping documents.** A rule-based pipeline (regex, gazetteer, optional OCR) extracts 10 fields from PDFs. Every value links to its page and offset, and the pipeline returns `null` instead of guessing. It runs as a FastAPI service with process-isolated workers and is evaluated on a held-out split.\
<sub>`Python` `FastAPI` `PyMuPDF` `Streamlit` `Docker` · 294 tests, 92% coverage in CI</sub>

### [Distributed Rate Limiter](https://github.com/Paarth01/rate-limiter)
**One shared quota across stateless gateway replicas.** A token bucket implemented as an atomic Redis Lua script, behind three FastAPI gateways and Nginx. A circuit breaker plus an explicit fail-open/fail-closed policy handle Redis outages.\
<sub>`Python` `Redis` `Lua` `Nginx` `Docker` · load-tested with Locust</sub>

### [Mini C Compiler & Debugger](https://github.com/Paarth01/C-Code-Compiler-and-Debugger)
**A C-subset compiler and stack VM built from scratch.** A hand-written lexer and recursive-descent parser feed semantic analysis, bytecode generation and a stack VM with call frames and a heap. You can step through programs from a CLI debugger or a WebSocket-driven web IDE.\
<sub>`Python` `Compilers` `FastAPI` `WebSockets` `React`</sub>

### [Real-Time Sales Analytics](https://github.com/Paarth01/real-time-sales-analytics)
**A streaming pipeline with anomaly alerts.** Avro events flow through Kafka with Schema Registry into PostgreSQL via idempotent inserts. The consumer computes tumbling-window aggregates with rolling z-score anomaly detection and sends throttled Slack/email alerts.\
<sub>`Python` `Kafka` `Avro` `PostgreSQL` `Docker` · 37 tests</sub>

### [Store Intelligence](https://github.com/Paarth01/Store-Intelligence-Real-time-Retail-Analytics-Pipeline)
**Retail analytics from CCTV footage.** YOLOv8 with ByteTrack turns video into visitor events (entry, zone dwell, re-entry). A FastAPI service then serves funnels, heatmaps, anomaly checks and a live Server-Sent Events dashboard. Built for the Purplle Tech Challenge 2026.\
<sub>`Python` `YOLOv8` `OpenCV` `FastAPI` `SQLite` `SSE` · 40 tests</sub>

<details>
<summary><b>More projects</b></summary>
<br>

| Project | What it is |
|---|---|
| [Code Plagiarism Detector](https://github.com/Paarth01/plagiarism-detector) | Winnowing, Greedy String Tiling, AST normalisation and program-dependence-graph comparison, implemented from the papers |
| [LL(1) Grammar Debugger](https://github.com/Paarth01/LL-1-Grammar-Debugger-Visual-Parser) | Left-recursion removal, left factoring, FIRST/FOLLOW and LL(1) table construction with conflict detection, plus parse-tree visualisation |
| [Explainable Multimodal Skin Diagnosis](https://github.com/Paarth01/explainable-multimodal-skin-diagnosis) | B.Tech major project: a controlled study of fusing clinical metadata with frozen DINOv2 features on HAM10000, using lesion-grouped cross-validation |
| [codebase-handover-assistant](https://github.com/Paarth01/codebase-handover-assistant) | A TypeScript VS Code extension with hybrid BM25 + vector retrieval and a deterministic citation validator (in progress) |

</details>

## Tech stack

| Area | Tools I've used in the projects above |
|---|---|
| Languages | Python, TypeScript, C, C++, SQL, JavaScript |
| Backend | FastAPI, REST, WebSockets, Server-Sent Events, Node.js |
| Data & infrastructure | PostgreSQL, Redis, SQLite, Kafka, Docker, Nginx, Linux |
| Testing & CI | pytest, Vitest, ruff, mypy, GitHub Actions |
| ML | PyTorch, scikit-learn, YOLOv8, OpenCV, Hugging Face Transformers |

## Experience & collaboration

- **Technical Programs Lead**, The Designovation Hub (student organisation): I coordinate technical workshops and manage the team that delivers them.
- **Team projects:** I contributed a notifications API module with tests and the Docker setup to [AssetFlow](https://github.com/Akhil-P7/AssetFlow/pulls?q=is%3Apr+author%3APaarth01) (2 merged PRs), and frontend–backend integration to [VidyutDhara](https://github.com/Akhil-P7/VidyutDhara/pull/1).

## Certifications & achievements

- Oracle Cloud Infrastructure 2025 Certified **AI Foundations Associate**, Oracle (Oct 2025)
- **AWS Cloud Practitioner Essentials**, Amazon Web Services (Apr 2025)
- **Graph-E-thon 3.0**: Top 15 of 900+ teams

## Education

**B.Tech, Computer Science & Engineering**, Graphic Era (Deemed to be University), Dehradun (2023–2027)
