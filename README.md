<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Theodore (@linqopsx)" src="./assets/header-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://linqopsx.github.io"><img alt="Blog" src="https://img.shields.io/badge/Blog-linqopsx.github.io-0F172A?style=flat-square" /></a>
  <a href="https://github.com/lec-org"><img alt="LEC Studio" src="https://img.shields.io/badge/Studio-@lec--org-0071E3?style=flat-square" /></a>
  <a href="https://github.com/linqopsx/codex-usage-monitor"><img alt="Codex Usage Monitor" src="https://img.shields.io/badge/Flagship-codex--usage--monitor-10B981?style=flat-square" /></a>
  <a href="https://github.com/linqopsx/suipu"><img alt="SuiPu" src="https://img.shields.io/badge/Android-SuiPu-6366F1?style=flat-square" /></a>
</p>

---

### About

Computer Science undergraduate and core member at **[@lec-org](https://github.com/lec-org)**. I focus on practical, local-first software with clean systems boundaries — from real-time AI developer telemetry and collaborative document engines to zero-dependency native utilities.

- **Local-First AI Tooling** — OpenAI Codex plugin & telemetry engine, incremental JSONL log scanning, CLI/skill automation
- **Collaborative Web & Desktop** — CRDT (`Yjs`) sync & lock consistency, `Electron` + `React 19` + `TypeScript`, `PostgreSQL` full-text search
- **Minimalist Craft** — Zero-dependency Android Canvas rendering (`~650 KB` APK), strict security boundaries, reproducible tests

---

### Featured Project · Codex Usage Monitor

<table>
  <tr>
    <td width="54%" valign="middle">
      <a href="https://github.com/linqopsx/codex-usage-monitor">
        <img src="https://raw.githubusercontent.com/linqopsx/codex-usage-monitor/main/docs/preview-desktop-dark.png" alt="Codex Usage Monitor Dashboard" width="100%" />
      </a>
    </td>
    <td width="46%" valign="top">
      <strong><a href="https://github.com/linqopsx/codex-usage-monitor">codex-usage-monitor</a></strong><br/>
      <sub>Primary Maintainer · Node.js · React 19 · Codex Plugin · GPL-3.0</sub>
      <br/><br/>
      A local-first, zero-telemetry real-time observability dashboard and plugin for <b>OpenAI Codex (Desktop &amp; CLI)</b>:
      <ul>
        <li>Live TPS, TTFT, cache hit savings &amp; 5-segment context breakdown</li>
        <li>5-hour &amp; weekly quota depletion forecasting with elapsed-time markers</li>
        <li>Dedicated Guardian / auto-review deduplication &amp; per-step drilldown</li>
        <li>Loopback-only HTTP server with incremental <code>(mtime, size)</code> hot scan (&lt;10 ms)</li>
      </ul>
      <a href="https://github.com/linqopsx/codex-usage-monitor">Repository →</a> &nbsp;·&nbsp; <a href="https://github.com/linqopsx/codex-usage-monitor/releases">Releases →</a>
    </td>
  </tr>
</table>

---

### Open-Source & Maintained Work

| Project | Role | What it does | Stack |
| :--- | :--- | :--- | :--- |
| [**codex-usage-monitor**](https://github.com/linqopsx/codex-usage-monitor) | Primary Maintainer | Local-first real-time usage, TPS/TTFT, context & quota pace monitor for OpenAI Codex (Desktop & CLI) | `Node.js` `React 19` `Codex Plugin` |
| [**suipu** (随谱)](https://github.com/linqopsx/suipu) | Primary Maintainer | Offline, zero-dependency Android sheet music viewer with smooth hands-free auto-scrolling (`~650 KB` APK) | `Kotlin` `Android Canvas` `MIT` |
| [**lec-org/lec-orbit**](https://github.com/lec-org/lec-orbit) | Core Contributor | Unified studio desktop workbench, floating interaction ergonomics, realtime backend & plugin workshop | `TypeScript` `Electron` `React` |
| [**lec-org/lec-ui**](https://github.com/lec-org/lec-ui) | Studio Member | Apple HIG macOS 27 dual-layer React 19 UI library (WebGL2 Liquid Glass shell + zero-WebGL primitives) | `TypeScript` `React 19` `WebGL2` |
| [**ai-bot**](https://github.com/linqopsx/ai-bot) | Author | Automated RSS/X ingestion, SQLite deduplication, LLM summarization & FastAPI/RSS digest pipeline | `Python` `FastAPI` `SQLAlchemy` |

---

### Tooling & Stack

```text
Languages    TypeScript · JavaScript · Python · Kotlin · C++ · SQL
Web & App    React 19 · Electron · Vite / esbuild · Tiptap / ProseMirror · Yjs
Backend      Node.js · FastAPI · PostgreSQL (FTS) · Redis · SQLite · REST / WebSocket
Workflow     Git · GitHub Actions · Codex Plugins & Skills · Linux / Windows PowerShell
```

<p align="center">
  <sub>Writing technical notes at <a href="https://linqopsx.github.io">linqopsx.github.io</a></sub>
</p>
