## Vishnu Kchitti

I turn ambiguous, high-stakes workflows into software people can inspect and
trust. At a regional bank, that means running a 343M-row data platform used
across 14 departments. At Johnson & Johnson, it meant working with business
partners and subject-matter experts to turn competitive-intelligence questions
into a production RAG product.

The same approach fits forward-deployed engineering, legal tech, applied AI,
and business automation. Learn the process from the people doing the work.
Turn unclear rules into a usable system. Automate the routine parts while
keeping evidence, permissions, and approvals visible.

### Current GitHub snapshot

As of July 28, 2026: **525 commits across 22 repositories** in the past year,
**101 pull-request contributions**, and **34 PRs merged into `ryanbr/noop`**.
GitHub's broader public commit search returns 868, but it uses a different
index, so I do not present that as a clean lifetime total.

### Selected open-source work

**[noop + noop-cloud](https://github.com/vishk23/noop-cloud)**: I work in the
sensor-protocol and analytics layers of an offline WHOOP client, with
[34 PRs merged upstream](https://github.com/ryanbr/noop/pulls?q=is%3Apr+author%3Avishk23+is%3Amerged).
That work spans raw BLE decoding, Swift/Kotlin parity, cross-device data
reconciliation, and sleep-model evaluation. noop-cloud adds a self-hostable
MCP layer where agents can inspect health data but edits still require an
explicit propose, confirm, and undo trail.

**[liters-mobile](https://github.com/vishk23/liters-mobile)**: Litestream
v0.5-compatible SQLite replication embedded in iOS and Android apps. I stopped
building my own replica when I found a stronger Rust base, then fixed the
mobile integration and correctness problems real use exposed. Six changes are
currently open upstream.

**[rhapsode](https://github.com/vishk23/rhapsode)**: Open-source Mac dictation I
use every day. It races cloud transcription against a local whisper.cpp
fallback, checks the audio before removing suspected hallucinations, and ships
as a signed and notarized app.

**[arbiter](https://github.com/vishk23/arbiter)**: A paper-audit framework that
treats LLM-generated proofs as claims to verify, not answers to trust. A manual
audit found that only 16.3% of checker-passing results survived vacuity and
triviality checks.

**[screencp](https://github.com/vishk23/screencp)**: Chat-controlled screen-time
enforcement built around one rule: the model may reason about access, but the
phone remains the authority that enforces it.

### Stack

Python, SQL, PySpark, Microsoft Fabric, Azure, TypeScript, Swift, Kotlin, Rust,
SQLite, BLE, MCP, RAG, PostgreSQL, Z3, and CI/CD.

[Portfolio](https://vishnukchitti.com) · [LinkedIn](https://www.linkedin.com/in/vishnukchitti)
