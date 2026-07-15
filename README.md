## Vishnu Kchittibhooma

Software engineer. I build a regional bank's **enterprise data platform** —
Microsoft Fabric, 343M+ rows across the warehouse — and I spend nights on
low-level systems and AI tooling I actually use.

I like problems where the hard part is real: decoding a sensor's raw Bluetooth
buffer, making an LLM's output checkable by a proof engine, shipping a Mac app
that's signed, notarized, and fast enough to use every day.

### Open source

**[13 merged PRs into `ryanbr/noop`](https://github.com/ryanbr/noop/pulls?q=is%3Apr+author%3Avishk23+is%3Amerged)** — a 216★ offline WHOOP client.
Reverse-engineered WHOOP 5.0 BLE internals: decoded the raw 6-axis IMU offload
buffer, captured high-rate PPG waveforms, and shipped sleep/recovery scoring
fixes (Oura import correctness, motion-corroborated wake detection) across the
Swift and Kotlin codebases.

**[arbiter](https://github.com/vishk23/arbiter)** · [`pip install arbiter-debate`](https://pypi.org/project/arbiter-debate/) — Formal verification of
research-paper claims with multi-agent LLM debate + Z3/Knuckledragger proof
certificates. LLM extraction is untrusted; proof certificates are
machine-checked. Auditing miniF2F showed checker-passing rates collapse once
you test for vacuous proofs. Includes a systems paper.

**[rhapsode](https://github.com/vishk23/rhapsode)** — Open-source two-way Mac dictation. Cloud transcription (~0.6s)
racing a local whisper.cpp fallback, audio-evidence hallucination stripping,
per-app modes. Signed + notarized DMG.

**[noop-cloud](https://github.com/vishk23/noop-cloud)** — Self-hostable remote MCP server for WHOOP/Oura/Apple Health
data. Read-only biometrics tools over Streamable HTTP; append-only,
confirm-before-write edit journal. Runs on one small Fly machine + SQLite.

**[screencp](https://github.com/vishk23/screencp)** — Chat-controlled screen-time enforcement: an MCP server + iOS
Family Controls app that lets Claude/ChatGPT gate app access. The phone
enforces; the LLM decides when to let you back in.

### Stack

Data platform: Microsoft Fabric, PySpark, SQL, dimensional modeling.
Systems & tooling: Python, TypeScript, Swift, BLE, MCP, Z3/SMT.
