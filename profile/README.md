<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://decapodlabs.ai/assets/logo-b.png">
  <source media="(prefers-color-scheme: light)" srcset="https://decapodlabs.ai/assets/logo-a.png">
  <img alt="Decapod Labs" src="https://decapodlabs.ai/assets/logo-a.png" width="240">
</picture>

### Turn intent into software with fleet coherence.

**Spatial intent. Agent metacognition. Commit-bound proof.**

[decapodlabs.ai](https://decapodlabs.ai) &nbsp;&middot;&nbsp;
[Darkmatter](https://decapodlabs.ai/darkmatter/) &nbsp;&middot;&nbsp;
[Documentation](https://decapodlabs.ai/docs/) &nbsp;&middot;&nbsp;
[Marketplace](https://decapodlabs.ai/marketplace/) &nbsp;&middot;&nbsp;
[Research](https://decapodlabs.ai/research/) &nbsp;&middot;&nbsp;
[Trust &amp; Privacy](https://decapodlabs.ai/trust/)

</div>

---

Decapod Labs builds durable, local-first engineering infrastructure for autonomous software engineering. Agent governance is about judgment: install Decapod, tell your existing coding agent to use it in your repository, and keep prompting while your intent, rules, and commit-bound evidence stay with the code.

### The right to leave

> You should be able to fire your AI provider mid-task without losing your knowledge, governance or audit history.

This is a permanent Decapod Labs principle, and it applies to us as well. Decapod, Memoria, and Darkmatter Local run offline on your machine with zero account, zero model credentials, and zero covert telemetry, and work with Claude Code, Codex, Cursor, Antigravity, OpenCode, or your own harness. If a test fails halfway through a change, a new agent should be able to find the original goal, the rules it must respect, and the failing check from committed repository records without asking you to retell the conversation. Even if your team stops using Decapod Labs tools, committed Git history, `.decapod/governance.json`, living specifications, and Memoria files remain readable with ordinary tools like `git` and `jq`.

Be clear on what transfers and what does not: saved, committed project records travel with your repository, whereas provider chat transcripts, active agent sessions, uncommitted workspace edits, local credentials, and hosted-only service access do not transfer automatically and never grant write authority on their own. Read [The right to leave](https://decapodlabs.ai/#right-to-leave), the [documentation guide](https://decapodlabs.ai/docs/#right-to-leave), the [reproducible mid-task provider-switch case study](https://decapodlabs.ai/research/cases/right-to-leave/), and [hosted export and retention limits](https://decapodlabs.ai/trust/#procurement-data).

### The Covalent Stack

| Product | What it unlocks | Get started |
| :--- | :--- | :--- |
| [**Darkmatter**](https://decapodlabs.ai/darkmatter/) | **Know your software.** Spatial engineering workspace uniting repository topology, live agent activity, and commit-bound proof. Free locally; shared team custody with Darkmatter Pro. | `brew install decapodlabs/tap/darkmatter && darkmatter` |
| [**Decapod**](https://github.com/DecapodLabs/decapod) | **Decapod gives agents metacognitive autonomy.** Open-source, agent-agnostic Rust governance kernel operated by coding agents for intent, custody, isolated worktrees, living specs, and commit-bound validation. | `brew install decapodlabs/tap/decapod` |
| [**Memoria**](https://github.com/DecapodLabs/memoria) | **Never forget.** Git-backed knowledge and persistent memory substrate for Personal Memoria coding preferences across projects and shared project knowledge across agents. | `brew install decapodlabs/tap/memoria` |
| [**Amnion**](https://github.com/DecapodLabs/amnion) | Fast, LLM-free terminal interface for orchestrating coding agents with spatial intent and fleet coherence. | `cargo install amnion-ai` |
| [**Pincher**](https://github.com/DecapodLabs/pincher) | Rust-first agent execution engine built on Decapod for bounded, proof-backed software engineering. | [Repository](https://github.com/DecapodLabs/pincher) |
| [**Dactyl**](https://github.com/DecapodLabs/dactyl) | Portable datastore connector for local SQLite and hosted repository-scoped persistence. | [Repository](https://github.com/DecapodLabs/dactyl) |

### Explore

- **Try Darkmatter in the browser (zero install):** [decapodlabs.ai/darkmatter](https://decapodlabs.ai/darkmatter/)
- **Official Homebrew tap:** [`DecapodLabs/homebrew-tap`](https://github.com/DecapodLabs/homebrew-tap)
- **Verified Darkmatter binary releases:** [`DecapodLabs/darkmatter-releases`](https://github.com/DecapodLabs/darkmatter-releases)
- **Reproducible research & studies:** [`DecapodLabs/accountable-agentic-execution`](https://github.com/DecapodLabs/accountable-agentic-execution)
