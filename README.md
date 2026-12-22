<a href="https://www.sahilahmed.site"><img src="assets/banner.gif" width="100%" alt="A dim pixel-art room: a fighting game on an old TV, laptops on the desk, a glowing heater, and two cats at the window watching the snow"></a>
<p align="right"><sub>Pixel art by <a href="https://1041uuu.tumblr.com/post/163321662673">1041uuu (Toyoi Yuuta)</a></sub></p>

# hey, i’m sahil.

I build retrieval and agent systems at [Fulcrum Digital](https://fulcrumdigital.com/), and the harnesses that show where they go wrong. After hours, I build things that can replay their own failures.

**[portfolio](https://www.sahilahmed.site)** &nbsp;·&nbsp; [github (work)](https://github.com/FD01741) &nbsp;·&nbsp; [résumé](https://drive.google.com/file/d/1w9L4SdYKe0YbC_hroxO3voRYQLr47pgc/view?usp=sharing) &nbsp;·&nbsp; [linkedin](https://www.linkedin.com/in/sahilahmedkhan) &nbsp;·&nbsp; [x](https://x.com/sahilkahmed) &nbsp;·&nbsp; [email](mailto:sahilahmedpbuh@gmail.com)

### <img src="assets/projects.png" width="36" align="absmiddle" alt=""> Check my work

**[Chronos](https://github.com/sahilahmed21/Chronos)** · Rust  
A Raft key-value store tested in a simulator that controls time, network and disk, so every failure replays from its seed. Plant a stale-read bug and watch the checker catch it:

```sh
cargo run -p chronos-sim --release --features mutants -- --mutant get-from-memory --seeds 1 --start 148
# detected=1 first_seed=148 checks=Linearizability
```

**[Atlas](https://github.com/sahilahmed21/Atlas)** · Python  
An LLM gateway that records an agent’s run, then replays it byte for byte without calling the model. The demo does that for 96 scripted runs, with no API key and no GPU:

```sh
pip install -r requirements-gateway.txt
python evals/demo.py
# "replay_identical": true, "model_calls_during_replay": 0
```

**[eBPF observability agent](https://github.com/sahilahmed21/eBPF-Observability-Agent)** · Rust  
Times HTTP, gRPC and streamed LLM calls from the Linux kernel, with no change to the app. It read a 50 ms endpoint as 50.7 ms on WSL2 and k3s. My first overhead figure didn’t reproduce, so I [retracted it and published the new one](https://github.com/sahilahmed21/eBPF-Observability-Agent/blob/main/docs/overhead.md).

**[HopGraph](https://github.com/sahilahmed21/hopgraph)** · Python  
Reviews dependency upgrades and cites the evidence for each finding. On a [real ESLint 9 to 10 pull request](https://github.com/tgmarinho/t3-stack-turbo/pull/815), it traced the broken lint to an import nobody had declared. [Try it in the browser.](https://sahilahmed21.github.io/hopgraph/)

### <img src="assets/oss.png" width="36" align="absmiddle" alt=""> Merged upstream

In [SelfGraph](https://github.com/hydra-db/selfgraph), which builds versioned knowledge graphs for AI agents:

- A citation check accepted `2021-03-05` when the source said `2021-05-03`. [Dates now have to match in order.](https://github.com/hydra-db/selfgraph/pull/1533)
- A delete cut off halfway could lose an item’s history for good. [The history is now written first.](https://github.com/hydra-db/selfgraph/pull/1589)
- The embedding cache held 282 MiB for a 6,000-entity graph. [It now stops at 64 MiB.](https://github.com/hydra-db/selfgraph/pull/1473)

[![Live count of my merged pull requests in other people’s repositories](https://img.shields.io/github/issues-search?query=author%3Asahilahmed21%20is%3Apr%20is%3Amerged%20-user%3Asahilahmed21&label=merged%20pull%20requests&style=flat-square&labelColor=091420&color=66ed74)](https://github.com/search?q=author%3Asahilahmed21+is%3Apr+is%3Amerged+-user%3Asahilahmed21&type=pullrequests)

### <img src="assets/work.png" width="36" align="absmiddle" alt=""> Day job

Full time at Fulcrum Digital since January 2026, after interning there in 2025. The code is private, but the commits show up on [my work account](https://github.com/FD01741).

- **Document agent.** Hybrid search and a tool-using agent whose answers have to pass citation checks.
- **Evaluation harness.** Replays a failed answer to find the step that lost it: retrieval, evidence selection or the citation check.
- **Chat assistant.** Streaming, shared projects and scoped memory. It writes documents in a locked-down Kubernetes pod per job.
- **Usage analytics.** The consumer side of a Postgres change stream: deduplicated by log position, with backpressure and a dead-letter queue.
- **Shared context, in development.** A graph of requirements, code and decisions, so an agent can see what a change affects.

Python, LangGraph, Qdrant, FastAPI, PostgreSQL, RabbitMQ, Kubernetes.
