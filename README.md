# Clinical Trials AI Suite

> **Agentic systems for the clinical trial lifecycle —
> from protocol design through eligibility analysis, competitive benchmarking, and endpoint prediction.**

A coherent suite of four production agentic systems that together cover the analytical workload sitting between a clinical research team and the [ClinicalTrials.gov](https://clinicaltrials.gov) corpus. Each sub-project is independently runnable; the suite is designed to compose end-to-end.

---

## Why this suite exists

Clinical research teams spend disproportionate analyst time on tasks that are, fundamentally, structured retrieval and reasoning over a public corpus: *what protocol structure should this trial use?*, *who qualifies?*, *how does this design compare to historical trials?*, *what endpoints have worked here before?*

These questions don't need novel science. They need:

- **Reliable retrieval** over the trial corpus and uploaded protocol PDFs
- **Structured reasoning** that distinguishes inclusion from exclusion, hypothesis from outcome, primary endpoint from secondary
- **Citation-backed outputs** so a regulator, reviewer, or PI can audit every claim
- **Speed** — collapsing multi-hour analyst workflows into minute-scale agent runs

This suite is the agentic-systems answer to that workload.

---

## Architecture at a glance

```mermaid
flowchart LR
    A["Trial Sponsor /<br/>Research Team"] --> B[Protocol Design Generation]
    B --> C[Inclusion-Exclusion Analyzer]
    C --> D[Benchmark Comparison]
    D --> E[Endpoint Prediction]
    E --> F["Evidence-backed<br/>Decision Support"]

    G["ClinicalTrials.gov<br/>Corpus"] -.->|FAISS retrieval| C
    G -.->|FAISS retrieval| D
    G -.->|FAISS retrieval| E

    H["Uploaded Protocol<br/>Documents"] -.->|Vectorized chunks| C
    H -.->|Vectorized chunks| D

    style B fill:#e3f2fd,stroke:#1976d2,color:#000
    style C fill:#e8f5e9,stroke:#388e3c,color:#000
    style D fill:#fff3e0,stroke:#f57c00,color:#000
    style E fill:#fce4ec,stroke:#c2185b,color:#000
```

The four agents share three architectural primitives:

1. **FAISS-based semantic retrieval** layered over local protocol PDFs and the ClinicalTrials.gov corpus
2. **Async / batch processing** via FastAPI services for throughput at scale
3. **Structured JSON outputs** with NCT-level citations and per-claim confidence scoring

---

## The four sub-systems

| # | System | Role in the lifecycle | Headline result | Repo |
|---|--------|----------------------|-----------------|------|
| 1 | **Protocol Design Generation** | Drafts a full clinical trial protocol from a structured prompt | Async agentic RAG pipeline composing GPT-driven markdown → PDF protocols | [→ Repo](https://github.com/tanayanand12/Protocol-Design-PDF-Gen-Agent) |
| 2 | **Inclusion-Exclusion Analyzer** | Extracts and analyzes eligibility criteria; matches patient profiles | **20+ trials processed per query in under 90s** at >92% extraction accuracy | [→ Repo](https://github.com/tanayanand12/Clinical-Trials-Inclusion-Exclusion-Analyzer) |
| 3 | **Benchmark Comparison** | Compares a candidate protocol against ClinicalTrials.gov for competitive analysis | Multi-step pipeline: ingestion → FAISS semantic search → GPT comparative analysis | [→ Repo](https://github.com/tanayanand12/Clinal-Trials-Benchmark-Comparison-Agent) |
| 4 | **Endpoint Prediction** | Surfaces comparable historical trials and predicts evidence-backed endpoints | **Endpoint research compressed from 2–3 hours → under 60 seconds per query**; async retrieval cut inference time by 50% | [→ Repo](https://github.com/tanayanand12/clinical-trials-endpoint-prediction) |

---

## Sub-project deep dives

### 1. Protocol Design Generation

Generates draft clinical trial protocols from structured study parameters (indication, phase, population, intervention) using an async agentic RAG pipeline.

**Architecture highlights:**
- Async, non-blocking pipeline orchestration
- GPT-driven markdown composition with structured section templates
- markdown → PDF post-processing for regulator-ready output

**Stack:** Python · FastAPI · OpenAI API · asyncio · Pydantic · markdown-pdf · Docker

---

### 2. Inclusion-Exclusion Analyzer

The eligibility brain of the suite. Ingests trial documents, performs FAISS semantic search, and auto-generates structured eligibility profiles with NCT-level citations and per-trial similarity scores — eliminating manual protocol review entirely.

**Architecture highlights:**
- Comprehensive RAG pipeline with `DocumentRetriever`, `ClinicalTrialInclusionExclusionAgent`, and `RAGPipelineManager` for batch/async dispatch
- Query enrichment layer that supercharges the original user query before retrieval
- Vectorizer + chunker pre-processing for AI-digestible document units
- Frontend-ready JSON contract with explicit schema for `Inclusion`, `Exclusion`, and `Similarity` arrays — including TypeScript-defined data contracts for zero-friction frontend integration

**Output structure:**
- Structured Inclusion / Exclusion bullets in renderable markdown
- Per-trial similarity score (0–100, sortable for visualization)
- Verbatim citation strings with NCT IDs preserved
- Confidence score per criteria-extraction pass
- Pipeline-step trace (retrieval, query enhancement, criteria extraction)

**Headline metrics:** Processes 20+ trials per query in under 90 seconds at >92% extraction accuracy.

**Stack:** Python · LangChain · OpenAI APIs · FastAPI · FAISS · Google Cloud Storage · Docker

---

### 3. Benchmark Comparison

Multi-step AI pipeline that ingests local clinical trial documents, performs FAISS semantic search against ClinicalTrials.gov, and auto-generates detailed comparative analysis reports via GPT — enabling rapid competitive assessment without manual protocol review.

**Architecture highlights:**
- Dual-corpus retrieval: local uploaded protocols + remote ClinicalTrials.gov vectors
- Comparative reasoning layer that surfaces design-level deltas (population, endpoints, duration, arms)
- Report synthesis with structured side-by-side tables

**Stack:** Python · LangChain · OpenAI APIs · FastAPI · FAISS · GCP Cloud Storage · Docker

---

### 4. Endpoint Prediction

Surfaces comparable historical trials for a given drug-indication pair, extracts outcome timepoints, and generates evidence-backed endpoint predictions — turning a 2–3 hour endpoint-research task into a sub-minute query.

**Architecture highlights:**
- Async retrieval with concurrency-tuned batching (50% inference time reduction vs. sync baseline)
- Endpoint-extraction pass over retrieved similar trials
- Evidence-grounded prediction layer with per-prediction citation traceability

**Stack:** Python · FastAPI · OpenAI APIs · FAISS · GCP (Cloud Run, Cloud Storage) · Docker

---

## Composing the suite end-to-end

A typical research-team workflow chains the four agents:

```mermaid
sequenceDiagram
    participant Team as Research Team
    participant PD as Protocol Design
    participant IE as Inclusion-Exclusion
    participant BC as Benchmark Comparison
    participant EP as Endpoint Prediction

    Team->>PD: Study parameters
    PD-->>Team: Draft protocol (PDF)
    Team->>BC: Draft + corpus query
    BC-->>Team: Comparative analysis vs. historical trials
    Team->>IE: Draft + candidate patient profiles
    IE-->>Team: Eligibility match w/ similarity scores
    Team->>EP: Drug + indication
    EP-->>Team: Predicted endpoints w/ evidence
```

Each agent emits structured JSON the next agent can ingest — no manual data shuffling between stages.

---

## Shared technical foundations

| Concern | Approach |
|---------|----------|
| Retrieval | FAISS indexes (versioned, GCP-hosted serverless variant available — see [Serverless Vector DB](https://github.com/tanayanand12/Serverless-Vector-DB---FAISS-on-GCP-Buckets)) |
| Reasoning | OpenAI APIs (GPT-class models) with structured-output prompting |
| Async / scale | FastAPI services with async batch processing |
| Citation integrity | NCT-ID preservation through every pipeline stage; verbatim citation strings |
| Output contracts | TypeScript-defined frontend contracts where applicable; JSON schemas with explicit field paths |
| Containerization | Docker / Docker Compose per sub-project |

---

## Status

| Sub-project | State | Production-readiness |
|-------------|-------|---------------------|
| Protocol Design Generation | Functional pipeline | Pre-production; metric instrumentation pending |
| Inclusion-Exclusion Analyzer | Functional with full FE contracts | **Production-ready**, deployed in client engagements |
| Benchmark Comparison | Functional | Pre-production |
| Endpoint Prediction | Functional with async optimization | **Production-ready**, deployed in client engagements |

---

## When to use this suite

**Strong fit:**
- Clinical operations teams running competitive landscape analyses
- CROs evaluating protocol feasibility against historical evidence
- Research groups planning endpoint strategies for novel indications
- Patient-recruitment workflows needing structured eligibility extraction

**Not a fit:**
- Real-time patient-facing decision support (this suite is research-tooling, not clinical decision support; outputs are evidence-summaries, not diagnoses)
- Trials requiring private EHR integration (current scope is public corpus + uploaded protocol documents)

---

## About the author

Built and maintained by **Tanay Anand** ([@tanayanand12](https://github.com/tanayanand12)) — Applied AI Researcher working at the intersection of agentic systems, biomedical NLP, and production ML.

Related research artifact: [Medical Research Agent](https://github.com/tanayanand12/Medical-Research-Agent) — six-agent LangChain pipeline for biomedical literature synthesis at IIT Jodhpur Ayurtech CoE.

For collaboration, feedback, or recruiting: [LinkedIn](https://www.linkedin.com/in/tanay-anand-702555229) · [tanay.anand12@gmail.com](mailto:tanay.anand12@gmail.com)

---

## License

MIT across all sub-projects unless otherwise noted in individual repositories.

---

*This index README is the canonical entry point. Each sub-project repo contains its own deep-dive technical documentation, setup instructions, and API contracts.*