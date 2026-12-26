# Sami Rusani

I build tools for teams shipping AI agents. I focus on the failures that are hard to catch in a demo: a tool that stops receiving events after startup, a package that publishes with incomplete metadata, or a credential that ends up in a log.

I founded [900 Labs](https://900labs.com). I also invest in early-stage technology companies. If you’re building an agent or a developer platform, [get in touch](#get-in-touch).

## What I’m building

### [FiveFold](https://github.com/samrusani/FiveFold) · Can you trust your AI agent?

An agent reports that it placed one purchase order. The ledger shows two. The first order went through, but the reply never arrived, so the agent tried again.

I built FiveFold to catch failures like this. It simulates procurement, interrupts agents mid-task and checks the ledger against what the agent reported. You can run the same scenario with and without a gateway that prevents the duplicate order.

[See the two runs side by side](https://github.com/samrusani/FiveFold#what-demo-1-shows) · [Try it locally without a model key](https://github.com/samrusani/FiveFold/blob/main/docs/your-own-agent.md#quick-start)

**[LLM Project Wiki](https://github.com/samrusani/llm-project-wiki) · Memory for coding agents**

I adapted [Andrej Karpathy’s LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) for long-running software projects. It connects code to the decisions behind it and records when to revisit them. [See how a one-line CSV fix could break monthly reconciliation.](https://github.com/samrusani/llm-project-wiki/blob/main/EXAMPLE.md)

**[LLM Personal Wiki](https://github.com/samrusani/llm-personal-wiki) · Memory you can read and correct**

A Markdown wiki that helps a personal AI assistant distinguish lasting preferences from one-off exceptions. [Try the example: a workshop moves to the afternoon. Do you still need to fly?](https://github.com/samrusani/llm-personal-wiki/blob/main/EXAMPLE.md)

## Five fixes that shipped upstream

### OpenAI Cookbook · Make voice evaluations more reliable

- **[Reject truncated WAV recordings (#3205)](https://github.com/openai/openai-cookbook/pull/3205).** I changed the audio reader to reject recordings with fewer frames than the WAV header declares, so evaluations no longer run on silently shortened audio.
- **[Count each tool call once (#3221)](https://github.com/openai/openai-cookbook/pull/3221).** When a task required two calls to the same tool, one invocation could count for both. I fixed the progress and results summaries so each required call needs a distinct invocation.

### MCP Registry · Catch broken metadata before publication

A server could publish a repository entry without a URL or source. I added validation that returns a specific error when either is missing. I kept the field optional so servers with no repository still publish. Tests cover both paths through the publish endpoint.

[Merged change](https://github.com/modelcontextprotocol/registry/pull/1555) · [Code and tests](https://github.com/modelcontextprotocol/registry/pull/1555/files)

### OpenHuman · Keep startup timing from disabling event handlers

If a component tried to subscribe before the event bus was ready, the app recorded the work as complete. That component could miss events until restart. I made registration retryable until it succeeds, then checked that a second attempt can’t install duplicate handlers.

[Merged change](https://github.com/tinyhumansai/openhuman/pull/5400) · [Code and tests](https://github.com/tinyhumansai/openhuman/pull/5400/files)

### LeakPro · Keep database credentials out of logs

A data extraction example printed its database password alongside ordinary settings. I changed the output to show `<redacted>` while preserving the other diagnostics and the password supplied to PostgreSQL. I checked the output with three synthetic passwords.

[Merged change](https://github.com/aidotse/LeakPro/pull/480) · [Code](https://github.com/aidotse/LeakPro/pull/480/files)

## Open source contributions

I've also contributed to [Haystack](https://github.com/deepset-ai/haystack/pull/12435) and [Prefect](https://github.com/PrefectHQ/prefect/pull/22830), and co-authored a [Hermes Agent desktop fix](https://github.com/NousResearch/hermes-agent/pull/122034).

<details>
<summary><strong>Verified 2026 contribution record</strong></summary>

### Hermes Agent

- [#81282 / #122034](https://github.com/NousResearch/hermes-agent/pull/122034) — Fixed attachment chips clipping beneath sticky messages in Hermes Desktop; [co-authored the merged fix](https://github.com/NousResearch/hermes-agent/commit/e0483a17d0c5e2b42190bf7d7ab0b7bbdd1e78bc).
- [#59743 / #70283](https://github.com/NousResearch/hermes-agent/pull/70283) — Added persisted enable/disable controls for Desktop MoA presets.
- [#60048 / #61951](https://github.com/NousResearch/hermes-agent/pull/61951) — Recovered provider runtime auth from shared OAuth state.
- [#47884 / #58754](https://github.com/NousResearch/hermes-agent/pull/58754) — Prevented updater failure when `/Applications` is unwritable.

### OpenClaw

- [#74398](https://github.com/openclaw/openclaw/pull/74398) — Fixed verbose-full Control UI tool expansion.
- [#65203](https://github.com/openclaw/openclaw/pull/65203) — Fixed cron isolated-run session persistence and stale transcripts.
- [#92991](https://github.com/openclaw/openclaw/pull/92991) — Fixed missing attribution-base URL handling.

### OpenHuman

- [#5644](https://github.com/tinyhumansai/openhuman/pull/5644) — Preserved actionable API errors across feedback screens, with focused regression tests.
- [#5400](https://github.com/tinyhumansai/openhuman/pull/5400) — Kept subscriber registration retryable when the event bus wasn't ready.
- [#5103](https://github.com/tinyhumansai/openhuman/pull/5103) — Moved large Claude prompts out of Windows argv and improved launch-failure diagnostics.
- [#4786](https://github.com/tinyhumansai/openhuman/pull/4786) — Fixed approval cleanup races across chat and in-call routes.
- [#4716](https://github.com/tinyhumansai/openhuman/pull/4716) — Added localized MCP registry failures with API and UI regressions.
- [#4309](https://github.com/tinyhumansai/openhuman/pull/4309) — Added a documented CEF GPU-disable startup override for Windows.
- [#4232](https://github.com/tinyhumansai/openhuman/pull/4232) — Fixed cold-start chat file hydration from the artifact ledger.
- [#3746](https://github.com/tinyhumansai/openhuman/pull/3746) — Hardened deferred auth validation across transient `/auth/me` failures.
- [#3678](https://github.com/tinyhumansai/openhuman/pull/3678) — Added numeric-grounding rules and regression coverage for agent prompts.

### Prefect

- [#22830](https://github.com/PrefectHQ/prefect/pull/22830) — Updated Azure Container Instance documentation to the supported work-pool and worker workflow.

### Pydantic AI Harness

- [#613](https://github.com/pydantic/pydantic-ai-harness/pull/613) — Prevented filesystem writes from blocking on FIFO targets, with POSIX regression coverage and safety documentation.

### Paperclip

- [#4771](https://github.com/paperclipai/paperclip/pull/4771) — Added issue-list truncation metadata so API clients can safely detect preview descriptions.
- [#9105](https://github.com/paperclipai/paperclip/pull/9105) — Clarified execution-policy decision rationale across API errors, tests, and agent-facing documentation.
- [#8562](https://github.com/paperclipai/paperclip/pull/8562) — Added safe Office MIME inference and upload coverage.

### Tari

- [universe #3340](https://github.com/tari-project/universe/pull/3340) — Started the wallet sync countdown when an estimate became available.
- [tari #7918](https://github.com/tari-project/tari/pull/7918) — Removed a RustSec advisory with a narrow lockfile update.
- [tari #7915](https://github.com/tari-project/tari/pull/7915) — Updated the Cucumber/JUnit dependency path to released crates.
- [tari #7905](https://github.com/tari-project/tari/pull/7905) — Reduced base-node listening-state log noise with timed peer summaries.
- [tari #7904](https://github.com/tari-project/tari/pull/7904) — Corrected Minotari Docker Compose persistent-volume documentation.
- [tari #7792](https://github.com/tari-project/tari/pull/7792) — Added standalone offline signer Cucumber coverage with deterministic test-keystore support.
- [universe #3327](https://github.com/tari-project/universe/pull/3327) — Fixed recoverable node startup retries.
- [universe #3307](https://github.com/tari-project/universe/pull/3307) — Fixed Windows elevated auto-start disable handling.
- [universe #3191](https://github.com/tari-project/universe/pull/3191) — Fixed the first-send missing-file failure.
- [tari #7790](https://github.com/tari-project/tari/pull/7790) and [#7791](https://github.com/tari-project/tari/pull/7791) — Updated vulnerable Diesel and rustls-webpki dependencies.

### Other projects

- [MCP Registry #1555](https://github.com/modelcontextprotocol/registry/pull/1555) — Rejected incomplete repository metadata while still allowing it to be omitted; added regression coverage.
- [LeakPro #480](https://github.com/aidotse/LeakPro/pull/480) — Redacted PostgreSQL passwords from the extractor's printed options without changing how it connects.
- [Haystack #12435](https://github.com/deepset-ai/haystack/pull/12435) — Enabled mypy coverage for fetcher tests and made the sync and async lifecycle mocks explicit.
- [Governance #672](https://github.com/CarlMartinDahl/Governance/pull/672) — Prepared the repository for public collaboration by removing private references, anonymizing contract documentation, and adding contribution guidance.
- [MiroFish #584](https://github.com/666ghj/MiroFish/pull/584) — Sampled long ontology input across the document instead of truncating from the front.
- [MiroFish #588 / #731](https://github.com/666ghj/MiroFish/pull/731) — Added safe ARM64 Docker image builds.
- [Scrapling #360](https://github.com/D4Vinci/Scrapling/pull/360) — Added custom Chromium executable support for MCP browser tools.
- [Scrapling #358](https://github.com/D4Vinci/Scrapling/pull/358) — Review contribution: caught a duplicate-request checkpoint edge case before merge.
- [Scrapling #255](https://github.com/D4Vinci/Scrapling/pull/255) — Review contribution: prompted regression coverage for fingerprint kwargs and headers.
- [Dify #35004](https://github.com/langgenius/dify/pull/35004) — Fixed a Visual Editor tab-switch failure caused by JSON Schema URL construction.
- **OpenVPN** — [documented `--preresolve`](https://github.com/OpenVPN/openvpn/commit/032c13365d2f1d18fdfd4b87c2bc9042e0855d65) and clarified [`--float` UDP behavior](https://github.com/OpenVPN/openvpn/commit/401f629c6b01a4c8ed6e74c2e3e53fbc91078ec8).
- **Hermes Agent** — Added outbound Matrix mention payloads in [#8464 / #16821](https://github.com/NousResearch/hermes-agent/pull/16821).

</details>
    
---
 
## Get in Touch
 
- **X:** [@samrusani](https://x.com/samrusani)  
- **LinkedIn:** [samirusani](https://www.linkedin.com/in/samirusani/)  
- **Web:** [samirusani.com](https://www.samirusani.com)
