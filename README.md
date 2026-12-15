<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/header-mobile.svg" />
    <img src="assets/header.svg" alt="lakers-abing — exploring reliable AI agent systems" width="100%" />
  </picture>
</p>

<p align="center">
  Exploring reliable AI agent systems through small, verifiable open-source contributions.
  <br />
  关注 AI Agent 工程，以问题复现、最小修复与回归测试参与开源。
</p>

<p align="center">
  <code>Python</code> &nbsp; <code>TypeScript</code> &nbsp; <code>Agent tooling</code> &nbsp; <code>RAG &amp; Data ingestion</code> &nbsp; <code>Regression testing</code>
</p>

---

### Focus

- **Agent execution** — tool calls, configuration fallbacks, logging isolation, and storage integration.
- **Data ingestion** — consistent search/page budgets, URL deduplication, and CSV/reader edge cases.
- **Reliability** — reproduce the behavior, narrow the change, and verify with regression tests.

### Selected upstream contributions

10 merged pull requests across 5 open-source AI agent repositories — each scoped to a reproducible bug, minimal fix, and regression tests.

| Project | Contribution | Merged PRs |
| --- | --- | --- |
| **[DeerFlow](https://github.com/bytedance/deer-flow)** | Storage backend import resolution, scheduled-task fallback defaults, and MCP path handling | [#7017](https://github.com/bytedance/deer-flow/pull/7017) · [#6185](https://github.com/bytedance/deer-flow/pull/6185) · [#5815](https://github.com/bytedance/deer-flow/pull/5815) |
| **[Agno](https://github.com/agno-agi/agno)** | Web search page limits, `llms.txt` URL deduplication, and CSV carriage-return record parsing | [#10678](https://github.com/agno-agi/agno/pull/10678) · [#10671](https://github.com/agno-agi/agno/pull/10671) · [#10657](https://github.com/agno-agi/agno/pull/10657) |
| **[CrewAI](https://github.com/crewAIInc/crewAI)** | RAG CSV multiline record handling and logger level restoration after suppression | [#9388](https://github.com/crewAIInc/crewAI/pull/9388) · [#8215](https://github.com/crewAIInc/crewAI/pull/8215) |
| **[Microsoft Agent Framework](https://github.com/microsoft/agent-framework)** | Actionable file-write diagnostics for filesystem path collisions | [#8710](https://github.com/microsoft/agent-framework/pull/8710) |
| **[Folio](https://github.com/helsome/folio)** | Enforce provider enablement gates on cached data reads | [#274](https://github.com/helsome/folio/pull/274) |

<details>
<summary><b>Open pull requests (3)</b></summary>

These contributions are currently open and awaiting review.

- **[Agno](https://github.com/agno-agi/agno)** — [Count eligible pages toward the sitemap discovery cap (#10668)](https://github.com/agno-agi/agno/pull/10668)
- **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** — [Omit invalid timezone overrides from code execution (#137153)](https://github.com/NousResearch/hermes-agent/pull/137153)
- **[Craft Agents](https://github.com/craft-ai-agents/craft-agents-oss)** — [Hide SDK heartbeats from repeated tool rows (#1075)](https://github.com/craft-ai-agents/craft-agents-oss/pull/1075)

</details>

---

<p align="center">
  <a href="https://github.com/search?q=author%3Alakers-abing+is%3Apr+is%3Amerged&amp;type=pullrequests">Merged pull requests (10)</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/search?q=author%3Alakers-abing+is%3Apr&amp;type=pullrequests">Browse all pull requests →</a>
</p>
