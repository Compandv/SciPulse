[中文](README-zh.md) | English

# SciPulse

An open-source Research AI Agent platform for researchers and academic teams.

SciPulse starts with a focused research-reading assistant and is designed to evolve into a scalable research workflow system with multi-agent collaboration, user-imported skills, isolated workspaces, and commercialization-ready architecture.

## Vision

SciPulse is not just about calling an LLM. The goal is to build a research-native workflow platform that can:

- help researchers import, organize, read, compare, write, and analyze academic material
- split complex work across multiple specialized agents instead of overloading one general agent
- allow users to extend the system with their own skills, tools, prompts, and domain workflows
- reserve room for team collaboration, permissions, observability, and productization

## Development Strategy

The project follows a “go deep before going broad” strategy:

- Phase 1 focuses on research reading: ingestion, parsing, retrieval, citation grounding, summarization, and comparison
- Phase 2 expands into writing: translation, polishing, drafting, related-work organization, and revision
- Phase 3 expands into analysis: table extraction, experiment organization, lightweight analysis, and chart explanation
- The architecture is designed around multi-agent coordination from the start, but the first delivery should target the highest-value workflow first

## Planned Capabilities

### 1. Reading and Knowledge Base

- PDF / DOI / arXiv / BibTeX import
- metadata extraction and deduplication
- section parsing, chunk indexing, and citation grounding
- single-paper summary, cross-paper comparison, and key finding extraction
- citation-backed Q&A and research note export

### 2. Writing and Communication

- academic translation and terminology consistency
- abstract, introduction, and related-work draft generation
- paragraph polishing, rewriting, and structure improvement
- style adaptation for journals and conferences
- reviewer-style feedback and revision tracking

### 3. Data and Experiment Assistance

- table extraction and structuring
- experiment result summarization
- lightweight data analysis and explanation generation
- chart description and experiment sanity checking

### 4. Multi-Agent Collaboration

- specialized agent roles with coordinated task execution
- self-claiming tasks based on identity, tools, and context
- isolated workspaces for each agent
- shared task board, artifact pool, and citation index
- replayable runs, logging, retries, and human takeover

### 5. Skills and Extensibility

- user-imported custom skills
- custom tools, prompts, and workflow templates
- swappable LLM, embedding, and retrieval backends
- domain-specific agent configurations

### 6. Commercial Readiness

- multi-model routing and cost control
- user / team / project isolation
- audit logs, tracing, and runtime monitoring
- replaceable storage, vector DB, queue, and cache layers
- API-friendly and deployment-friendly architecture

## Multi-Agent Principles

SciPulse uses multiple agents because research tasks are naturally complex, evidence-heavy, and decomposable.

- Identity-driven: each agent has an explicit role, goal, permission set, and I/O boundary
- Self-claiming tasks: work enters a task pool and is claimed by the best-matching agent
- Workspace isolation: each agent owns a private scratchpad, temporary memory, and artifact space
- Explicit publishing: only published artifacts become visible to other agents
- Human in the loop: risky steps can require review, approval, reassignment, or rollback
- Replay and auditability: task chains, tool calls, citations, and outputs should be traceable

## Planned Agent Roles

| Agent Role | Responsibility | Typical Workspace Artifacts |
| --- | --- | --- |
| Orchestrator / Planner | break down goals, assign tasks, merge outputs, control flow | plans, dependency graphs, task states |
| Librarian | import papers, clean metadata, build indexes, manage the vault | paper records, citation maps, index states |
| Reader | read papers, extract findings, summarize, compare evidence | summaries, evidence snippets, comparison tables |
| Writer | translate, polish, draft, and restructure text | drafts, revisions, terminology lists |
| Analyst | parse tables, organize experiments, explain results | structured tables, analysis notes, chart descriptions |
| Reviewer | run quality checks, fact checks, and citation consistency checks | review comments, risks, revision suggestions |
| Skill Agent | execute user-imported skills or external tool workflows | skill outputs, tool execution logs |

## Development Checklist

> Note: the repository is still in the planning stage, so most items start as planning or not started.

| Step No. | Step Details | Progress |
| --- | --- | --- |
| 01 | Define the MVP around one core loop: paper ingestion → reading → retrieval Q&A → citation-backed summary → cross-paper comparison | 🟡 Planning |
| 02 | Set up the repository structure and engineering conventions for app layers, config, logging, and environments | ⚪ Not started |
| 03 | Design the core data model: Project, Paper, Chunk, Citation, Agent, Task, TaskRun, Skill, and Artifact | ⚪ Not started |
| 04 | Build the ingestion pipeline for PDF, DOI, arXiv, and BibTeX with metadata extraction and deduplication | ⚪ Not started |
| 05 | Implement parsing and indexing: OCR, section detection, chunking, vector indexing, citation anchors | ⚪ Not started |
| 06 | Implement the Reader agent for summaries, research questions, methods, conclusions, and limitations | ⚪ Not started |
| 07 | Implement cross-paper retrieval and comparison with evidence-backed answers and gap discovery | ⚪ Not started |
| 08 | Implement the multi-agent runtime: registration, task pool, task claiming, state machine, retries, logs | ⚪ Not started |
| 09 | Implement isolated agent workspaces with private memory, private scratchpads, and shared artifact publishing | ⚪ Not started |
| 10 | Implement the skills / plugin system for user-imported skills, tool registration, permissions, and versioning | ⚪ Not started |
| 11 | Expand the Writer agent with translation, polishing, related-work drafting, and revision workflows | ⚪ Not started |
| 12 | Expand the Analyst agent with table extraction, experiment organization, and lightweight analysis | ⚪ Not started |
| 13 | Add evaluation pipelines for citation accuracy, summary coverage, comparison consistency, cost, and latency | ⚪ Not started |
| 14 | Add productization capabilities: auth, project isolation, audit logs, multi-model config, deployment strategy | ⚪ Not started |
| 15 | Complete the product layer: web UI, task board, agent views, workspace inspector, export, and sharing | ⚪ Not started |

## Milestones

| Milestone | Goal | Signature Deliverables |
| --- | --- | --- |
| M1 Reading Core | make research reading genuinely useful | ingestion, parsing, retrieval Q&A, citation-backed summaries, paper comparison |
| M2 Agent Runtime | build real multi-agent infrastructure | task pool, agent identity, task claiming, workspace isolation, execution logs |
| M3 Writing Workflows | move from reading to output | translation, polishing, draft generation, revision support |
| M4 Analysis Support | move from text to experiment interpretation | table extraction, result organization, chart explanation, lightweight analysis |
| M5 Platform and Productization | prepare for teams and commercial use | permissions, observability, configuration, APIs, deployment, extension ecosystem |

## Suggested Repository Layout

```text
SciPulse/
├─ apps/
│  ├─ web/                 # Web UI: projects, paper vault, task board, agent views
│  └─ api/                 # API service: auth, orchestration, file management, model access
├─ packages/
│  ├─ core/                # domain models and shared logic
│  ├─ agent-runtime/       # multi-agent execution framework, task pool, state machine
│  ├─ retrieval/           # parsing, chunking, indexing, retrieval
│  ├─ prompts/             # prompt templates and task specs
│  ├─ skills/              # built-in skills and import mechanism
│  ├─ connectors/          # adapters for LLMs, embeddings, vector DBs, storage
│  └─ ui/                  # reusable frontend components (optional)
├─ evals/                  # evaluation datasets, metrics, and benchmarks
├─ docs/                   # architecture, roadmap, ADRs, and specifications
└─ scripts/                # setup, migration, and development scripts
```

## Skill Packaging Idea

SciPulse is planned to support user-imported skills for reusable domain workflows.

A skill may include:

- metadata: name, version, author, discipline, and I/O description
- prompt templates: summarization, review comments, experiment analysis, and more
- tool definitions: APIs, databases, calculators, format converters
- execution policy: when it runs, which agent can use it, and what permissions it needs
- assets: terminology files, templates, rules, and examples

Example structure:

```text
skills/
└─ literature-review/
   ├─ skill.yaml
   ├─ SKILL.md
   ├─ prompts/
   ├─ tools/
   └─ assets/
```

## Suggested Tech Stack

| Layer | Suggestion | Why |
| --- | --- | --- |
| Frontend | Next.js / React | good for interactive task boards and knowledge-base UX |
| Backend | Python + FastAPI | strong AI, parsing, and data-processing ecosystem |
| Queue | Redis + Celery / RQ / Arq | suitable for ingestion, indexing, and long-running jobs |
| Database | PostgreSQL | solid metadata and workflow storage |
| Vector Search | Qdrant / pgvector | semantic retrieval and citation recall |
| File Storage | local / S3 / MinIO | paper files, parsed artifacts, and exports |
| Model Access | OpenAI-compatible abstraction layer | easy switching across providers |
| Observability | Langfuse / OpenTelemetry | trace runs, cost, latency, and failures |

## Success Criteria

A useful research agent should do more than answer questions.

- answers should be grounded in citations whenever possible
- cross-paper comparisons should be structured and easy to verify
- agent execution should be visible through logs and intermediate artifacts
- users should be able to swap models, add skills, and connect their own tools
- the architecture should support both individual use and future team/commercial scenarios

## Current Status

- The repository is currently in the planning stage
- The README acts as a roadmap and architecture draft for now
- The recommended next step is to build M1, the reading core, before expanding into writing, analysis, and deeper multi-agent autonomy

## License

This project is open-source under the **MIT License**.
You can freely use, modify, fork, and develop it for commercial purposes.
