<div align="center">

# Pivot

**Evolutionary Workflow.**

Built by Pivot: AI employees finish long-running work — plan, decompose, execute, recover, and deliver, with full observability and human gates.

[![License](https://img.shields.io/badge/license-Source--available%20Non--Commercial-orange?style=flat-square)](LICENSE)

[Quick Start](#quick-start) · [Docs](docs/index.md) · [Contributing](CONTRIBUTING.md) · [中文](README.md)

<sub>License: source-available (PolyForm Noncommercial) · personal / research / non-commercial use · commercial use needs written authorization · <strong>not</strong> an OSI open-source license. See [License](#license).</sub>

</div>

---

## Overview

Pivot turns workflows into an organization that can evolve — AI employees with posts, duty shifts, approvals, and reports; experience lands in the Asset Center so the next round starts smarter. The control plane covers chat, Plan, Goal, task center, workflows, and observability.

Further reading: [Why Pivot](docs/user/explanation/why-evoflow.md) · [Ecosystem comparison (DeerFlow / Hermes / Codex / OpenClaw)](docs/user/explanation/ecosystem-comparison.md) · [Agent system](docs/user/explanation/agent-system.md)

---

## Capabilities

- **Chat / Plan / Goal** — everyday collaboration; reviewable plans before execution; long jobs in the background
- **Agent Teams · smart employees** — multi-agent division of labor; on-duty posts with checkpoint approval and reports
- **App Center / automation** — productize multi-node fixed business workflows; schedules and IM dispatch
- **Workspace · code index** — project-directory bounds; symbol/import graphs for agent retrieval
- **Self-evolution** — Asset Center (experience / reflection / profiles) so the next round starts smarter
- **Governance suite** — multi-account / SSO, cost ledger, ops observability, Security Center
- **Resource market** — install packs and extension apps; Skills and MCP for capability expansion
- **Sandbox & observability** — isolated execution; visible tasks, tool calls, and usage

---

## Quick Start

### Desktop installer

1. Install the desktop package.
2. Open the app → **Settings → Models** → add a provider and API key → test → set as primary.
3. Chat; use **Plan** for multi-step work and **Goal** for long-running jobs.

<details>
<summary>macOS: “damaged” / can’t be verified?</summary>

```bash
xattr -cr /Applications/Pivot.app
```

Or **System Settings → Privacy & Security → Open Anyway**.
</details>

Guides: [5-minute quick start](docs/user/getting-started/quick-start.md) · [Configure models](docs/user/tutorials/configure-models.md)

### Run from source

For contributors and self-hosters.

```bash
git clone 项目地址
cd Pivot
cp config.example.yaml config.yaml   # sandbox / tools / channels; models via the UI after start
```

Requires Git, Python 3.12+, Node.js 22+, [uv](https://docs.astral.sh/uv/), and pnpm 9+.

```bash
make check && make install && make dev
```

Windows: `.\scripts\windows\dev-stack-isolated.bat`

Open the entry URL, configure models in the UI, then verify chat. See [Configure models](docs/user/tutorials/configure-models.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Documentation

Full docs live under [`docs/`](docs/index.md):

- [Downloads](docs/user/getting-started/downloads.md)
- [Configure models](docs/user/tutorials/configure-models.md)
- [Plan mode](docs/user/guides/chat/plan-mode.md)
- [Skills](docs/user/guides/configuration/skill-management.md) · [MCP](docs/user/guides/configuration/tools-mcp.md)
- [IM channels](docs/user/guides/integration/im-channels.md)
- [FAQ](docs/user/guides/faq.md)

Local preview: `pip install -r requirements-docs.txt && mkdocs serve`

---

## Contributing

Bug reports, docs fixes, and PRs are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), agree to [CLA.md](CLA.md) before submitting, and follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). Report security issues privately per [SECURITY.md](SECURITY.md) — never paste API keys into public issues.

Also: [SUPPORT.md](SUPPORT.md)

Maintainers shipping a desktop release: **[RELEASE.md](RELEASE.md)** (VERSION / CHANGELOG / PRODUCT-NOTES / latest.json / tag).

---

## License

Copyright © 2026. [PolyForm Noncommercial License 1.0.0](LICENSE): source-available; personal, research, and non-commercial use allowed; **commercial use requires written authorization**. **Not an OSI open-source license.** Third-party terms (including ZCode Apache-2.0): [NOTICE](NOTICE). Authorship and contributor rights: [AUTHORS.md](AUTHORS.md), [CLA.md](CLA.md).

---

## Acknowledgements

Pivot is an independent product. Development drew design inspiration from [DeerFlow](https://github.com/bytedance/deer-flow), [Hermes Agent](https://github.com/NousResearch/hermes-agent), [OpenClaw](https://github.com/openclaw/openclaw), [OpenAI Codex](https://github.com/openai/codex), [LangGraph](https://github.com/langchain-ai/langgraph) / [LangChain](https://github.com/langchain-ai/langchain), [MCP](https://modelcontextprotocol.io), and [Tauri](https://tauri.app); portions of the UI, protocols, and services are also vendored from / adapted from [ZCode](https://github.com/zai-org/ZCode) (Z.AI Co., Ltd., Apache-2.0) — see the `ZCode (Apache License 2.0)` section of [NOTICE](NOTICE). The Xiaomi (小V) realtime voice path depends on and gratefully acknowledges [Pipecat](https://github.com/pipecat-ai/pipecat) (Daily, BSD-2-Clause) for its frame pipeline, interruption, and TTS orchestration (see [NOTICE](NOTICE)). Full notices: [NOTICE](NOTICE).

---

<div align="center">

Built by **Pivot** · [中文](README.md)

</div>
