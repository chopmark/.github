<div align="center">

<p><img src="https://raw.githubusercontent.com/chopmark/.github/main/profile/assets/banner.webp" width="100%" alt="Chopmark. Your agent proposes. You approve the exact rows."></p>

<p>
<a href="https://www.npmjs.com/package/chopmark"><img src="https://img.shields.io/npm/v/chopmark?style=flat-square&labelColor=18181b&label=npm" alt="npm version"></a>
<img src="https://img.shields.io/badge/status-not_yet_reviewed_for_production-8a3f6e?style=flat-square&labelColor=18181b" alt="Status: not yet reviewed for production use">
<img src="https://img.shields.io/badge/licence-Apache--2.0-3f3f46?style=flat-square&labelColor=18181b" alt="Licence: Apache-2.0">
<img src="https://img.shields.io/badge/built_with-Rust-3f3f46?style=flat-square&labelColor=18181b&logo=rust&logoColor=fafafa" alt="Built with Rust">
<img src="https://img.shields.io/badge/Postgres-13+-3f3f46?style=flat-square&labelColor=18181b&logo=postgresql&logoColor=fafafa" alt="Postgres 13 or later">
<img src="https://img.shields.io/badge/speaks-MCP-3f3f46?style=flat-square&labelColor=18181b&logo=modelcontextprotocol&logoColor=fafafa" alt="Speaks MCP">
<img src="https://img.shields.io/badge/telemetry-none-3f3f46?style=flat-square&labelColor=18181b" alt="Telemetry: none">
</p>

<p>
<a href="https://chopmark.dev/"><b>chopmark.dev</b></a> ·
<a href="https://chopmark.dev/docs/quick-start/">Quick start</a> ·
<a href="https://chopmark.dev/docs/">Documentation</a> ·
<a href="https://chopmark.dev/blog/">Blog</a> ·
<a href="https://github.com/chopmark/chopmark">Source</a>
</p>

</div>

<br>

Chopmark is a small local server that sits between a coding agent and your Postgres database.
The agent can read, and it can propose exact row updates. It cannot write.
You see every changed cell, before and after, as Postgres's own text.
Nothing is written until you approve.

<br>

<div align="center">
<img src="https://raw.githubusercontent.com/chopmark/.github/main/profile/assets/review-sheet.webp" width="100%" alt="An agent proposes changing one customer's plan from free to pro. The review sheet shows the database, the table, the primary key, the agent's reason, and the cell before and after. Nothing has been written.">
<sub>Illustration with example data.</sub>
</div>

<br>

## How it works

| | Step | What happens |
|:-:|:--|:--|
| **1** | **The agent proposes** | It connects over MCP and has five tools: `describe`, `read`, `propose`, `status`, `propose_undo`. There is no tool that writes. |
| **2** | **You review** | A local page shows each changed cell, before and after. You approve with a passphrase that the agent is not given. |
| **3** | **Chopmark checks, then writes** | In one transaction it compares the rows with what you saw. If anything changed, it writes nothing and marks the change stale. |
| **4** | **It tells you what happened** | Applied, not applied, or unknown. If the connection drops at commit, it says "unknown" until it can be certain. |

## What you can rely on

- **Exact values.** Every value travels as the text Postgres itself prints. Chopmark never turns a value into a number, a date or a boolean on the way.
- **No write you did not see.** The agent's database role can only read. Only an approved change is written, and only the cells you were shown.
- **No write onto changed rows.** A row that moved since your review stops the change.
- **Applied at most once.** An approved change cannot be applied a second time.
- **An honest answer after a failure.** A lost reply is reported as unknown, then settled from a record written in the same transaction as the change.

## What it does not do

- The quick local setup protects against mistakes. It does not protect against a hostile process running as you. A separate machine or operating-system user gives a real boundary.
- It handles updates to existing rows. Inserts and deletes come later.
- Approval is by passphrase today. Passkey approval comes later.

## Status

**Version 0.2.0 is released.** It runs on macOS and Linux.

```sh
npx chopmark init
npx chopmark serve
```

It has had an automated security audit of its code. It has not had a human security review, and it is not yet reviewed for production use. We will say so here when that changes.

| Repository | What it is | State |
|:--|:--|:--|
| [`chopmark`](https://github.com/chopmark/chopmark) | The server. One Rust binary. Apache-2.0. | Public. [Version 0.2.0](https://github.com/chopmark/chopmark/releases/tag/v0.2.0) |

<br>

<div align="center">
<sub>Apache-2.0 · No telemetry · <a href="https://chopmark.dev/">chopmark.dev</a></sub>
</div>
