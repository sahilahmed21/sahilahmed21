# Sahil Ahmed Khan

I build systems you can replay and measure: production retrieval and serving, kernel-level observability, and distributed protocols that fail on a seed — not a flake.

[GitHub (work)](https://github.com/FD01741)
&nbsp;·&nbsp;
[Portfolio](https://sahilahmed.site)
&nbsp;·&nbsp;
[LinkedIn](https://www.linkedin.com/in/sahilahmedkhan)
&nbsp;·&nbsp;
[X](https://x.com/sahilkahmed)
&nbsp;·&nbsp;
[Resume](https://drive.google.com/file/d/1w9L4SdYKe0YbC_hroxO3voRYQLr47pgc/view?usp=sharing)
&nbsp;·&nbsp;
[Email](mailto:sahilahmedpbuh@gmail.com)

Rust, Python, TypeScript · Raft, eBPF, vLLM, Qdrant, LangGraph · PostgreSQL, Redis, RabbitMQ, Kubernetes

---

## Experience

**Junior AI Scientist**, [Fulcrum Digital](https://fulcrumdigital.com/)  
Jan 2026 – Present · Pune, MH (Remote) · [Commit history](https://github.com/FD01741)

Production AI infrastructure on Nexus and Insights:

- Hybrid dense + BM25 retrieval with server-side Qdrant RRF, LLM query expansion, and two-stage cross-encoder rerank — **>85% Recall@10** on the production evaluation set.
- Replaced O(N²) usage-dashboard recompute with Debezium → RabbitMQ → per-event deltas — **>5×** query-latency improvement.
- LangGraph orchestration with tool-calling, citation-bound answers, validation, and retries — **>99%** end-to-end workflow success.
- Achira, an internal assistant with persistent memory, multi-model routing, and async document generation across 5 formats — **>97%** job completion in production.
- Qdrant ingestion with entity-aware hierarchical chunking and idempotent point IDs so re-index does not duplicate records.

**Artificial Intelligence Intern**, Fulcrum Digital  
Feb 2025 – Dec 2025

- Multi-agent LangGraph / CrewAI workflows for claims-anomaly detection; latency and quality eval across Hugging Face and hosted endpoints.
- Insurance and finance prototypes, including a QAOA-vs-classical portfolio optimizer, plus GPT-4.1 PDF extraction (OCR + vision + text) into structured output.

**Full-Stack Engineer Intern**, [Fugumobile](https://www.fugumobile.com/)  
Oct 2024 – Dec 2024

- Gemini + Perplexity conversational itineraries on live Thomas Cook data (React, Firebase, Tailwind).

---

## Selected work

**[Chronos](https://github.com/sahilahmed21/Chronos)** — deterministic simulation-tested Raft KV store (Rust)  
The protocol is a synchronous `step` function: no clocks, sockets, or filesystem in the core. A seeded simulator owns time, network, disk, and entropy; the same `step` runs against a production-style WAL. Swarm fuzz, SHA-256 trace digests, schedule minify, five Raft safety checkers plus linearizability. **1000-seed** batch clean in GitHub Actions.

**[Atlas](https://github.com/sahilahmed21/Atlas)** — multi-tenant LLM serving gateway (Python, FastAPI, vLLM)  
OpenAI-compatible API with tenant auth/quotas and round-robin, least-load, and prefix-aware routing. Replacing naive Hugging Face serving with vLLM gave a **5.5× p50** latency improvement on RTX 3050 / T4. Prefix-aware sticky routing **regressed TTFT** (2× in simulation, ~1.17× on dual live vLLM); mitigated with a load-gate.

**[eBPF observability agent](https://github.com/sahilahmed21/eBPF-Observability-Agent)** — zero-instrumentation tracing (Rust, Aya)  
Reconstructs HTTP/1.1, HTTP/2, and gRPC latency plus a live service map from syscalls and OpenSSL uprobes — no application changes. Kubernetes DaemonSet on k3s, OTLP export, sticky sampling. Full-fidelity tracing cost **~87% of a core** versus a **<2%** target; that measurement is why adaptive sampling and load-shed exist.

---

## Education

B.Tech, Information Technology — Madhav Institute of Technology & Science, Gwalior · 2022–2026
