# FewerOC

**Same coding tasks. About one-third fewer tokens on context-heavy work.**

Your agent does not need to pay for the same context over and over. FewerOC is
a small [OpenCode](https://opencode.ai) plugin that reduces what gets re-sent
with each model request: noisy logs, old file reads, bulky JSON, and duplicate
tool results. It works locally with deterministic rules. **No extra model
calls. No configuration. No telemetry. One file.**

**Proprietary freeware — free for personal and commercial use.**

[Download `feweroc.js`](https://github.com/DanielStrandt/FewerOC/releases/download/v1.5.0/feweroc.js) · [Install in three steps](INSTALL.md) · [See the evidence](BENCHMARK.md) · [Read the license](LICENSE.txt)

Current release: **v1.5.0** · 78,241 bytes · SHA-256:
`67F52EE5C8498777E8F019A5CF581FCAC0538912615C81BF0A9B255DA10AFF5C`

---

## Why use it

- **Spend fewer tokens on repetition.** Long sessions, noisy builds, and large
  repositories can keep resending information the model has already seen.
- **Keep your history.** FewerOC adjusts only the outgoing request. Persisted
  OpenCode conversation history is never rewritten.
- **Keep the clues.** Errors, warnings, file locations, and expected/got values
  remain available when logs are reduced.
- **Recover exact originals.** Omitted content gets a digest-verified handle
  bound to the session and project that produced it.
- **Install it and move on.** One file, no external dependencies, no account,
  and no options to tune.

## Measured results

Across two internal live validation suites: **1,120 coding episodes** and
**191,382,887 provider-reported tokens**. Each episode's task result was
checked with the project's own tests.

| Suite | Episodes | Pooled token savings | 95% CI |
|---|---:|---:|---|
| Material-rich (long sessions, logs, large repos/JSON) | 560 | **34.5%** | 25.9–40.1% |
| General all-category | 560 | **29.0%** | 17.0–35.7% |

- **60.5% estimated reduction** in the 10-scenario deterministic
  identical-request benchmark.
- Task completion: **268/280 with FewerOC vs 267/280 without** (material suite);
  **268/280 vs 271/280** (general suite). These observed differences are within
  model sampling variance.
- **0 plugin errors** across all 1,120 episodes.
- **0 observed request-growth violations** across the 10 deterministic
  scenarios, under the stated estimator-based measurement method.
- Median paired-episode savings: 28.2% (material), 15.4% (general).
- Estimated cost per verified successful task: **$0.0042 vs $0.0055** (material suite, list prices).
- Estimated monetary savings: **24.4%** (material), **22.6%** (general) — *estimated from recorded provider list prices, not invoices.*

**What those numbers mean:** the live suites ran on the historical **v1.3.2**
build, not the distributed **v1.5.0** file. Version 1.5.0 adds recovery
isolation and retention corrections; it passed a deterministic benchmark,
330-request soak, security regressions, and smoke tests. No new live campaign
was run on 1.5.0. The material-rich suite deliberately favors workloads with
compressible context; the general suite is the broader estimate. Four small
categories in the general suite averaged slightly negative, and one very large
greenfield category was unreliable in both arms. See [BENCHMARK.md](BENCHMARK.md)
and [full per-category results](benchmarks/RESULTS.md).

---

## Install in three steps

1. [Download `feweroc.js`](https://github.com/DanielStrandt/FewerOC/releases/download/v1.5.0/feweroc.js).
2. Copy it to `.opencode/plugins/feweroc.js` in your project (or
   `~/.config/opencode/plugins/feweroc.js` for all projects).
3. Run `/reload` in OpenCode.

That's it. No `npm install`, config file, or account.

**Requires:** OpenCode v2.5 or newer. Directly validated on v2.5.1 with Windows
11 and DeepSeek V4 Flash via DeepInfra. Other v2.5+ builds, operating systems,
and models are expected to work but have not been directly validated. Full
upgrade, uninstall, and checksum instructions: [INSTALL.md](INSTALL.md).

---

## What it does

On every model request, a deterministic local router inspects the outgoing
context and proposes smaller views of **old, completed tool results**:

- **Logs** — strips ANSI/progress noise, collapses exact and counter-varying repetition, keeps every error, warning, and location line.
- **Source reads** — older reads become declaration skeletons (20+ languages, exact-text fallback).
- **Superseded reads** — folded to one-line records only when a newer full copy is retained in the same request.
- **JSON/JSONL** — lossless re-encoding (schema-once rows), values never altered.
- **Fetched prose** — exact extractive paragraph selection; never paraphrased.
- **Duplicates** — byte-identical results collapse to a pointer.
- **Tool catalog** — session-sticky pruning, only when the schema saving is large.

Omitted content is bound to the session and project that produced it. A valid
handle cannot recover content from another session or project, and changed
workspace files are never served as the original.

**Protected from all transformations:** system and user messages, tool-call
pairings, the newest results, files you named in the current message, files
under active edit, error-typed results, and exact-output requests.

Omitted content carries a `fw_…` handle. `feweroc_expand` returns the exact
original bytes (SHA-256 verified), a line range, or up to eight ranges per call.

## How admission works

OpenCode does not expose provider tokenizers to plugins, so FewerOC uses
conservative interval estimates. Every candidate transformation must pass
same-request accounting that includes **all** added bytes — handle headers,
recovery tool schema, option deltas — against the bytes removed:

> `lower(baseline mutable) − upper(candidate mutable) ≥ 0` and above a materiality threshold.

If that inequality fails, the native request is sent unchanged. No request-growth
violations were observed in the deterministic validation benchmark under its
stated measurement method (0 of 10 scenarios). This is an estimator-based
admission rule, not a mathematical proof against every provider tokenizer.

If FewerOC is idle (nothing worth compressing), it adds no model-visible
content: no tool schemas, no handles, no system text. Its own tool listing
lines are removed from the request. Runtime overhead is local CPU only,
bounded by a 400 ms deadline after which the native request passes through.

## Privacy and security

- No network calls, no telemetry, no accounts, no phone-home.
- Imports only Node builtins: `node:fs`, `node:path`, `node:crypto`.
- No source maps, no embedded private source, no subprocesses, no `eval`.
- Local counters only; `/feweroc-status` shows estimated same-request savings.
- Recovery artifacts: ≤4,000,000 chars / 200 entries in memory, 1,000,000 chars
  per artifact, durable retention 200 entries with a 7-day TTL. Details and
  cleanup in [PRIVACY.md](PRIVACY.md).
- Uninstall is deleting the file; cleanup instructions in [PRIVACY.md](PRIVACY.md).

See [SECURITY.md](SECURITY.md) for the threat model, reporting process, and
known limitations.

## Requirements and compatibility

- **Validated:** OpenCode v2.5.1 desktop/CLI on Windows 11; model `deepinfra/deepseek-ai/DeepSeek-V4-Flash-0731`.
- **Expected but unverified:** other OpenCode v2.5+ builds, other operating systems, other providers/models.
- **Not claimed:** equivalent savings across models; future OpenCode versions.

## Licensing

Proprietary freeware. Free to use personally, professionally, and commercially.
See [LICENSE.txt](LICENSE.txt) for the full terms, including restrictions on
redistribution and competing products. A short license notice is embedded in
the artifact header; the full terms are in [LICENSE.txt](LICENSE.txt).

## Documentation

| Document | Contents |
|---|---|
| [INSTALL.md](INSTALL.md) | Install, upgrade, uninstall, verify checksum |
| [FAQ.md](FAQ.md) | Common questions and honest limits |
| [ARCHITECTURE.md](ARCHITECTURE.md) | 28-component design and data flow |
| [BENCHMARK.md](BENCHMARK.md) | Results, methodology, limitations |
| [benchmarks/RESULTS.md](benchmarks/RESULTS.md) | Full per-category tables |
| [benchmarks/REPRODUCE.md](benchmarks/REPRODUCE.md) | Recompute stats; black-box A/B tool |
| [SECURITY.md](SECURITY.md) | Security model and vulnerability reporting |
| [PRIVACY.md](PRIVACY.md) | What is observed, stored, and sent |
| [SUPPORT.md](SUPPORT.md) | Support policy and issue template |
| [CHANGELOG.md](CHANGELOG.md) | Version history |
| [release/RELEASE_NOTES.md](release/RELEASE_NOTES.md) | This release |

---

*FewerOC is an independent project. It is not affiliated with, endorsed by, or
sponsored by OpenCode or any model provider. Benchmark figures describe the
validated environment and workload; your results will vary. The per-request
admission rule reduces estimated request size; it does not guarantee
whole-task token or cost reductions for every workload.*

