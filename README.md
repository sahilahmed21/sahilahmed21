<a href="https://www.sahilahmed.site"><img src="assets/banner.gif" width="100%" alt="A dim pixel-art room: a fighting game on an old TV, laptops on the desk, a glowing heater, and two cats at the window watching the snow"></a>

# Hey, I’m Sahil.

I work on AI agents and the backend under them at [Fulcrum Digital](https://fulcrumdigital.com/). Right now I’m building a way for coding agents to look up why a piece of code was written before they change it.

Outside work I mostly build things and then try to break them.

- **[Atlas](https://github.com/sahilahmed21/Atlas)** records an AI agent’s run and replays it without calling the model. [800 recorded responses](https://github.com/sahilahmed21/Atlas/tree/master/results/real-pilot) came back byte for byte. 209 of those are errors, mostly me hitting the rate limit.
- **[Theseus](https://github.com/sahilahmed21/theseus)** is a training runtime in Rust. I trained a tiny GPT [1,000 times](https://github.com/sahilahmed21/theseus#results) with random `kill -9`, and every run ended on the same bytes as one I left alone. It’s CPU only, tested on one laptop. I also checked [what other training tools do when you resume](https://github.com/sahilahmed21/theseus/blob/main/resume/RESULTS.md): double the batch size partway through and Accelerate skips 48 of 192 samples without saying so.
- **[Chronos](https://github.com/sahilahmed21/Chronos)** is a Raft key-value store in Rust with a simulator that replays a failure from its seed. The simulator catches all 19 bugs I planted. It had mostly missed [seven real ones](https://github.com/sahilahmed21/Chronos#real-bugs-found), which are now fixed. You can [plant a bug and watch it break in your browser](https://sahilahmed21.github.io/Chronos/).

I had also planned a memory manager for agent sandboxes. I measured first, and between tool calls the median sandbox held 0 MiB of private memory, so [I didn’t build it](https://github.com/sahilahmed21/hibernia/blob/main/docs/ARTICLE.md).

Most of my open-source work is in [SelfGraph](https://github.com/hydra-db/selfgraph). Its citation check accepted `2021-03-05` when the source said `2021-05-03` ([fixed](https://github.com/hydra-db/selfgraph/pull/1533)), and a delete cut off halfway could lose an item’s history ([also fixed](https://github.com/hydra-db/selfgraph/pull/1589)).

[Portfolio](https://www.sahilahmed.site) · [Writing](https://www.sahilahmed.site/writing) · [Résumé](https://drive.google.com/file/d/1w9L4SdYKe0YbC_hroxO3voRYQLr47pgc/view?usp=sharing) · [LinkedIn](https://www.linkedin.com/in/sahilahmedkhan) · [Email](mailto:sahilahmedpbuh@gmail.com)
