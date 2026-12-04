<p align="center">
  <a href="https://github.com/NaoYUN77/Piko">
    <img src="./banner.svg" alt="NaoYun — Building Piko" width="100%" />
  </a>
</p>

> Most AI agents live in someone else's cloud tab and forget you by morning.
> I'm building the opposite: **a private agent on your own VPS** that consolidates memory while you sleep, operates a real browser when APIs don't exist, and never exposes a single API port.

---

### Flagship · [Piko](https://github.com/NaoYUN77/Piko)

[![Latest Release](https://img.shields.io/github/v/release/NaoYUN77/Piko?style=flat-square&color=18181b&labelColor=09090b)](https://github.com/NaoYUN77/Piko/releases/latest)
[![License](https://img.shields.io/badge/License-AGPL--3.0--only-18181b?style=flat-square&labelColor=09090b)](https://github.com/NaoYUN77/Piko/blob/main/LICENSE)
[![Clients](https://img.shields.io/badge/Clients-Web%20%7C%20Windows%20%7C%20Android-18181b?style=flat-square&labelColor=09090b)](https://github.com/NaoYUN77/Piko/releases/latest)

- **Event-driven & One-Shot Runtime** — Dual-level inbox (0-token deterministic routing + Main Agent), stateless one-shot sub-agents with exit-on-approval checkpoints, idempotent receipts, and TTL leases.
- **Nightly Dreaming Memory** — Consolidates conversations inside an isolated staging copy, applies file-by-file via CAS, with one-command snapshot rollback.
- **On-Demand Browser + Human Takeover** — Bundled Headful Chromium sidecar (~10 MiB idle) streamed live to Web, Windows & Android for one-tap QR / CAPTCHA takeover.
- **Zero Public API Exposure** — Native Android (Kotlin + Compose), Windows Desktop (Tauri), and Web connected peer-to-peer over EasyTier mesh.

```sh
curl -fsSL https://raw.githubusercontent.com/NaoYUN77/Piko/main/deploy.sh | bash
```

---

### What I'm Obsessing Over Now

| Focus | Direction |
| --- | --- |
| **Context Engineering** | Prefix-cache-preserving context builders, append-only memory projection & pre-compaction flushes |
| **Agent Evals** | Real-world personal agent golden sets, bad-case regressions & token/latency budgets |
| **Security Boundaries** | Host-enforced approval gates & `{{secret:...}}` blind credential injection |

### Other Experiments

- **[JD-PULL](https://github.com/NaoYUN77/JD-PULL)** — Job-posting crawler that doubles as an MCP server for agent pipelines.
- **[agentic-rag-from-any-text-formatting](https://github.com/NaoYUN77/agentic-rag-from-any-text-formatting)** — Agentic retrieval across messy, arbitrary document formats.

---

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-09090b?style=flat-square&logo=typescript&logoColor=fafafa" />
  <img src="https://img.shields.io/badge/Node.js-09090b?style=flat-square&logo=nodedotjs&logoColor=fafafa" />
  <img src="https://img.shields.io/badge/Rust%20%2F%20Tauri-09090b?style=flat-square&logo=rust&logoColor=fafafa" />
  <img src="https://img.shields.io/badge/Kotlin%20%2F%20Compose-09090b?style=flat-square&logo=kotlin&logoColor=fafafa" />
  <img src="https://img.shields.io/badge/SQLite-09090b?style=flat-square&logo=sqlite&logoColor=fafafa" />
  <img src="https://img.shields.io/badge/Docker-09090b?style=flat-square&logo=docker&logoColor=fafafa" />
</p>

<p align="center">
  <sub>Always open to collaborations, PRs, and deep dives on personal AI agents.</sub>
</p>