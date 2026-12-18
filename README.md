# FewerOC

**Spend fewer tokens. Get more out of OpenCode.**

In **2,240 live coding episodes** on the shipped v1.5.1 build, FewerOC used
**39.3% fewer total tokens** and lowered **estimated API cost per verified
successful task by 33.3%** across the combined, token-weighted benchmark.
Savings varied by model: **29.2% with DeepSeek V4 Flash** and **42.1% with
NVIDIA Nemotron 3.5 Lightning**. Observed task completion was 95.4% without
FewerOC and 94.3% with it; equivalence has not been established.

FewerOC is a free, automatic token optimization plugin built for
[OpenCode](https://opencode.ai). It reduces redundant context sent to your AI
model, helping coding sessions consume fewer tokens while keeping important
information available.

**One file · Zero configuration · Zero runtime package dependencies · Zero telemetry**

**Proprietary freeware — free for personal and commercial use.**

[⬇ Download FewerOC v1.5.1](https://github.com/DanielStrandt/FewerOC/releases/download/v1.5.1/feweroc.js) · [All releases](https://github.com/DanielStrandt/FewerOC/releases) · [Installation guide](INSTALL.md) · [Benchmark evidence](BENCHMARK.md) · [License](LICENSE.txt)

## Measured savings, not just smaller prompts

FewerOC v1.5.1 was internally tested across **2,240 live coding episodes**,
two model families, 18 distinct workload categories, and **813,202,056
provider-reported tokens**. The tests compare complete coding tasks with and
without the plugin. Each episode underwent functional verification using
project-specific tests or acceptance checks; not every episode passed.

### Results by model and workload

| Metric | DeepSeek V4 Flash | NVIDIA Nemotron 3.5 Lightning |
|---|---:|---:|
| General workload token savings | 28.5% | 36.1% |
| Context-heavy workload token savings | 29.7% | 45.6% |
| Combined pooled token savings | **29.2%** | **42.1%** |
| Combined estimated API cost savings | 21.2% | 36.1% |
| Live coding episodes | 1,120 | 1,120 |

### Complete task efficiency, all tests combined

| Metric | Without FewerOC | With FewerOC |
|---|---:|---:|
| Coding episodes | 1,120 | 1,120 |
| Total tokens consumed | 505.96M | 307.25M |
| Estimated API cost | $17.1443 | $11.3111 |
| Successfully verified tasks | 1,068 | 1,056 |
| Task completion rate | 95.36% | 94.29% |
| Estimated cost per successful task | $0.01605 | $0.01071 |
| Average model steps | 14.59 | 14.58 |
| Median execution time | 14.67 sec | 14.71 sec |
| Mean execution time | 29.82 sec | 32.37 sec |

Across all tests, FewerOC consumed **198.7 million fewer tokens**: **39.3%
token-weighted pooled savings** (95% confidence interval: 30.0–45.4%).
Estimated API costs were **34.0% lower**, and estimated cost per verified
success was **33.3% lower**, including the cost of unsuccessful attempts.
There were **zero recorded plugin errors in 1,120 plugin-enabled episodes**.

The observed completion rate decreased **1.07 percentage points**. Median
execution time changed by +0.25%, while mean time increased **8.6%**. No
formal task-quality equivalence or speed improvement is claimed.

**Validation environment:** FewerOC v1.5.1, OpenCode v2.5.1, Windows 11,
DeepSeek V4 Flash and NVIDIA Nemotron 3.5 Lightning through DeepInfra. The
39.3% headline is token-weighted; Nemotron accounts for a larger share of
total token consumption. Monetary figures are estimates from recorded
provider list prices, not invoices. Results vary by workload and model.

[Full benchmark report](BENCHMARK.md) · [Per-category results](benchmarks/RESULTS-v151.md) · [Methodology](benchmarks/METHODOLOGY.md) · [Verify the statistics](benchmarks/REPRODUCE.md)

## Install in three steps

1. [Download `feweroc.js`](https://github.com/DanielStrandt/FewerOC/releases/download/v1.5.1/feweroc.js).
2. Place it at `.opencode/plugins/feweroc.js` in your project.
3. Run `/reload` in OpenCode.

That's it. No `npm install`, configuration file, account, or additional API
key. For all projects, use:

| Operating system | Installation location |
|---|---|
| Windows | `%USERPROFILE%\.config\opencode\plugins\feweroc.js` |
| macOS / Linux | `~/.config/opencode/plugins/feweroc.js` |

**Requirements:** OpenCode v2.5 or newer. Directly validated on v2.5.1 under
Windows 11. Other operating systems and OpenCode builds have not been directly
validated. See [INSTALL.md](INSTALL.md) for complete setup, upgrade, uninstall,
and checksum instructions.

## Why FewerOC?

AI coding agents repeatedly send accumulated working context to their models.
As sessions grow, this can include thousands of lines of build logs,
previously inspected files, bulky structured responses, and duplicate tool
results. Much of it has already served its purpose but still consumes context
on later requests. FewerOC automatically reduces eligible older content before
model dispatch.

| Without FewerOC | With FewerOC |
|---|---|
| Repeated verbose logs | Compact views designed to retain diagnostics |
| Large repetitive JSON and JSONL | Structural compaction of eligible data |
| Older source reads | Smaller, recoverable representations |
| Superseded reads | Compact records when replacement information exists |
| Duplicate tool results | Compact references to repeated content |
| Large tool catalogs | Selective schema reduction when savings justify it |
| Lengthy fetched documentation | Extractive selection without AI summaries |

Source reduction uses declaration heuristics across 20+ languages, with an
exact-text fallback where a suitable reduction cannot be identified. All
automatic optimization decisions are deterministic and local; they require
**no auxiliary model calls**.

### Where it helps most

Long sessions, existing repositories, multi-stage changes, verbose build or
test suites, large API responses, repeated file inspection, and tool-heavy
workflows. Selected log-heavy workloads saved **52.9% with DeepSeek** and
**75.5% with Nemotron** in the general suite. Small one-shot tasks have less
opportunity for reduction and may see little benefit or higher whole-task
token consumption.

## Designed to protect your work

FewerOC transforms the **outgoing model request**, not persisted OpenCode
conversation history. Its protection rules cover system and user instructions,
tool-call relationships, active edits, recent results, files named in the
current request, exact-output requirements, and error-typed results. Log and
search reductions retain common diagnostics by text pattern; that is not a
formal guarantee for every format.

Eligible omission views carry a `fw_…` handle. `feweroc_expand` can return
digest-verified original content or requested line ranges while it remains
available and the session is authorized. Recovery is scoped to the producing
session and project. Changed workspace files are never substituted for
verified originals. Some reductions, including JSON compaction and
superseded-read folds, do not create recoverable handles; JSON compaction is
not lossless for every numeric or duplicate-key representation. See the
[fidelity boundaries](ARCHITECTURE.md#fidelity-and-recovery-boundaries).

Every proposed reduction must pass conservative same-request accounting for
handles, recovery schemas, and other overhead. Candidates that fail admission
checks are rejected, and internal errors fall back to the native request.
OpenCode does not expose exact provider tokenizers to plugins, so this is an
**estimator-based admission rule**, not a universal guarantee.

### Security and reliability testing

| Validation | Result |
|---|---:|
| Unit and integration tests | 58/58 passed |
| Live coding episodes | 2,240 |
| Tested model families | 2 |
| Recorded plugin errors | 0 |
| Deterministic request-replay scenarios | 7 |
| Deterministic estimated token reduction | 60.5% |
| Observed request-growth violations under the estimator | 0 |
| Compression-heavy soak requests | 330 |
| Soak compression admissions | 240 |
| Authorized recovery operations | 22 |
| Cross-session recovery denials | 30 |
| Soak exceptions | 0 |

Additional protections include bounded local recovery storage, retention
controls, session and project authorization, filesystem containment checks,
and native-request fallback. These mechanisms reduce optimization risk but do
not guarantee identical model behavior or savings on every task.

[Technical architecture](ARCHITECTURE.md) · [Security model](SECURITY.md)

## See your savings

Run `/feweroc-status` inside OpenCode to inspect local optimization activity,
estimated request-level savings, and recovery statistics. These counters are
estimates for the same request, not provider-reported whole-task savings.
Manually requesting status may consume ordinary model tokens.

For a complete comparison on your own project and model, use the published
[black-box A/B tools](benchmarks/REPRODUCE.md). Try FewerOC during a normal
coding workflow, particularly a longer session, and evaluate the results for
yourself.

## Privacy

FewerOC runs locally inside OpenCode. It has no telemetry, tracking, external
optimization service, runtime package dependencies, or plugin-initiated network
communication. It does not permanently modify native conversation history.
OpenCode still contacts your configured model provider normally.

Omitted tool output may be retained in bounded local recovery storage. Limits,
retention, authorization, and cleanup are documented in [PRIVACY.md](PRIVACY.md).
To uninstall, remove the plugin file and reload OpenCode; the privacy guide
explains how to clear residual local data. The distributed JavaScript is
inspectable and contains no aggressive obfuscation or hidden activation.

## Transparent and reproducible evidence

The public [reproducibility pack](repro/README.md) includes the fixture
generator, exact task prompts, sanitized A/B harness, acceptance tests,
captured deterministic requests, and black-box replay tools. The
[benchmark data](benchmarks/data/v151/README.md) contains raw records from all
2,240 retained live episodes, and the
[verification tools](benchmarks/REPRODUCE.md) recompute the published figures.
Complete [per-category results](benchmarks/RESULTS-v151.md) include unfavorable
outcomes. The experiments have not been independently reproduced by a third
party.

Comparisons are against native OpenCode; no head-to-head superiority over
other optimization plugins is claimed. Some small-task and very large
greenfield workloads had negative savings. Two Nemotron material batches were
rerun after a provider-credit interruption; interrupted batches were replaced,
not trimmed, and the [incident evidence](benchmarks/data/v151/incident/README.md)
is public. Validation covers two models, one provider, one operating system,
and one OpenCode version. Independent testing is welcome.

| Resource | What it covers |
|---|---|
| [Benchmark report](BENCHMARK.md) | Performance, validation, and limitations |
| [Detailed results](benchmarks/RESULTS-v151.md) | Every tested workload category |
| [Reproduction guide](benchmarks/REPRODUCE.md) | Statistics and A/B testing |
| [Reproducibility pack](repro/README.md) | Fixtures, prompts, tests, and replay tooling |
| [Methodology](benchmarks/METHODOLOGY.md) | How the measurements were collected |
| [Architecture](ARCHITECTURE.md) | 28-component design and fidelity boundaries |
| [Installation](INSTALL.md) | Setup, upgrades, and checksums |
| [Security](SECURITY.md) | Protections, limits, and reporting |
| [Privacy](PRIVACY.md) | Local data handling and cleanup |
| [FAQ](FAQ.md) | Common questions and limits |
| [Changelog](CHANGELOG.md) | Release history |
| [Support](SUPPORT.md) | Reporting issues |

## Free for individuals and teams

FewerOC is **proprietary freeware**, available without charge for personal,
professional, educational, and commercial use. No subscription, account,
activation, or recurring software fee. Deployment is one file copy;
uninstallation is file removal. See the [full license](LICENSE.txt) for terms
and restrictions on redistribution and competing products.

## Feedback

Tried FewerOC? Share your OpenCode version, model, workload type, and observed
results through [GitHub Issues](https://github.com/DanielStrandt/FewerOC/issues).
Independent benchmarks, security reviews, constructive criticism, and
real-world performance reports are welcome. If FewerOC helps your work,
consider starring the repository so others can discover it.

[⬇ Download FewerOC v1.5.1](https://github.com/DanielStrandt/FewerOC/releases/download/v1.5.1/feweroc.js)

*FewerOC is independent and is not affiliated with or endorsed by OpenCode or
any model provider. Results describe the tested environment and workloads;
individual token savings, costs, execution time, and task completion vary.*
