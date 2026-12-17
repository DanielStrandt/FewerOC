# FewerOC

**Spend fewer tokens. Get more out of OpenCode.**

Across 1,120 live coding episodes, FewerOC used **32.5% fewer total tokens**
and cut **estimated API cost per verified successful task by 23.4%**. On
context-heavy work, token savings reached **34.5%**, with comparable observed
task completion in the tested environment. These live results were measured on
v1.3.2; the current v1.5.0 release was verified separately.

FewerOC is a free, automatic token optimization plugin built for
[OpenCode](https://opencode.ai). It reduces redundant context sent to your AI
model, so long sessions spend less on information the model has already seen
while keeping important coding context available.

**One file · Zero configuration · No package dependencies · Zero telemetry**

**Proprietary freeware — free for personal and commercial use.**

[⬇ Download FewerOC v1.5.0](https://github.com/DanielStrandt/FewerOC/releases/download/v1.5.0/feweroc.js) · [All releases](https://github.com/DanielStrandt/FewerOC/releases) · [Installation guide](INSTALL.md) · [Benchmark evidence](BENCHMARK.md) · [License](LICENSE.txt)

## Measured savings, not just smaller prompts

FewerOC was evaluated across **1,120 live coding episodes** and **191.4 million
provider-reported tokens**, comparing complete tasks with and without the
plugin. Every task was checked against its project's own verification tests.

| Metric | General workloads | Context-heavy workloads |
|---|---:|---:|
| Total token savings | **29.0%** | **34.5%** |
| Estimated API cost savings | 22.6% | 24.4% |
| Estimated cost savings per verified success | 21.7% | 24.7% |
| Task completion without FewerOC | 96.8% | 95.4% |
| Task completion with FewerOC | 95.7% | 95.7% |
| Average execution-time reduction | 4.3% | 1.9% |

Across both suites combined: **37.1 million fewer tokens**, **23.4% lower
estimated cost per verified success**, and **zero plugin errors in 560
plugin-enabled episodes**. Cost per success includes the cost of unsuccessful
attempts. The observed completion rates were comparable; the results do not
establish identical task quality on every workload.

**Evidence context:** These live results come from the historical **v1.3.2**
optimization build, tested with OpenCode v2.5.1 on Windows 11 and DeepSeek V4
Flash via DeepInfra. The distributed **v1.5.0** file adds security and
retention corrections. It passed separate deterministic, regression, soak,
and installation checks, but has not undergone a new full live campaign.
Monetary figures use recorded provider list prices, not invoices. Results vary
by workload and model; the context-heavy suite intentionally favors workloads
with more compressible context.

[Full benchmark report](BENCHMARK.md) · [Per-category results](benchmarks/RESULTS.md) · [Methodology](benchmarks/METHODOLOGY.md) · [Verify the statistics](benchmarks/REPRODUCE.md)

## Install in three steps

1. [Download `feweroc.js`](https://github.com/DanielStrandt/FewerOC/releases/download/v1.5.0/feweroc.js).
2. Place it at `.opencode/plugins/feweroc.js` in your project.
3. Run `/reload` in OpenCode.

That's it. No `npm install`, configuration file, account, or additional API
key. For all projects, use `~/.config/opencode/plugins/feweroc.js` on macOS or
Linux, or `%USERPROFILE%\.config\opencode\plugins\feweroc.js` on Windows.

**Requirements:** OpenCode v2.5 or newer. Directly validated on v2.5.1; other
v2.5+ builds, operating systems, and models have not been directly validated.
See [INSTALL.md](INSTALL.md) for upgrade, uninstall, and checksum instructions.

## Why FewerOC?

AI coding agents repeatedly send accumulated context to their models. As a
session grows, that can mean thousands of lines of logs, previously inspected
files, large structured responses, and duplicate tool results. FewerOC
automatically reduces eligible older context before each model request.

| Without FewerOC | With FewerOC |
|---|---|
| Repeated verbose logs | Compact views that retain diagnostics |
| Large repetitive JSON and JSONL | Lossless structural compaction |
| Older source reads | Smaller, recoverable representations |
| Superseded reads | One-line records when a newer full copy is retained |
| Duplicate tool results | References to retained content |
| Large tool catalogs | Selective schema reduction when savings are material |

Fetched prose uses exact extractive selection, never model-written summaries.
Source reads can become declaration skeletons across 20+ languages, with an
exact-text fallback. The reductions use deterministic local rules and make
**no additional model calls**.

FewerOC is most useful in long sessions, existing repositories, verbose test
suites, large API responses, and repeated file inspection. Small one-shot
tasks usually have less context to reduce.

## Designed to protect your work

FewerOC changes the **outgoing request**, not persisted OpenCode conversation
history. System and user messages, tool-call pairings, the newest results,
files named in your current message, active edit targets, error-typed results,
and exact-output requests are protected from transformation. Log reduction
retains errors, warnings, locations, and expected/got values.

Reduced content carries a `fw_…` recovery handle. `feweroc_expand` can return
the exact original bytes, a line range, or up to eight ranges per call. Recovery
verifies the digest and is bound to the session and project that produced the
content. Availability is subject to the documented storage and retention
limits; changed workspace files are never served as the original.

Every candidate reduction passes conservative same-request accounting that
includes added handles, recovery schemas, and other overhead. If the estimated
gain is too small or an internal check fails, FewerOC sends the native request.
OpenCode does not expose provider tokenizers to plugins, so this is an
**estimator-based rule**, not a guarantee for every tokenizer.

The v1.5.0 artifact passed **58/58 unit and integration tests**, a 330-request
compression-heavy soak, and a deterministic replay showing **60.5% estimated
reduction with zero observed request-growth violations** under its stated
estimator. A 400 ms local deadline bounds routing before native fallback.
These protections reduce risk; they do not guarantee identical model behavior
or savings on every task.

[Technical architecture](ARCHITECTURE.md) · [Security model](SECURITY.md)

## See your savings

Run `/feweroc-status` inside OpenCode to inspect local activity and estimated
request-level savings. For a whole-task comparison on your own project and
model, use the published [black-box A/B tool](benchmarks/REPRODUCE.md).

## Privacy

FewerOC runs locally inside OpenCode. It makes **no plugin-initiated network
calls**, collects no telemetry, and needs no additional credentials or external
optimization service. OpenCode still communicates with your configured model
provider as usual.

Omitted tool output may be held in bounded local recovery storage. The limits,
retention period, and cleanup steps are in [PRIVACY.md](PRIVACY.md). To
uninstall, remove the plugin file and reload OpenCode.

## Transparent evidence

The public package includes raw episode records, statistical verification
tools, unsuccessful runs, unfavorable workload results, and methodological
limitations. Four small-task categories in the general suite averaged slightly
negative, and one very large greenfield category in the context-heavy suite
was unreliable in both arms at this model tier. Equivalent savings across
other models or providers, whole-task cost savings, and matching task quality
are not guaranteed.

| Resource | What it covers |
|---|---|
| [Benchmark report](BENCHMARK.md) | Performance, validation, and limitations |
| [Detailed results](benchmarks/RESULTS.md) | Every tested workload category |
| [Reproduction guide](benchmarks/REPRODUCE.md) | Statistics verification and your own A/B runs |
| [Methodology](benchmarks/METHODOLOGY.md) | How the numbers were computed |
| [Architecture](ARCHITECTURE.md) | Technical design and data flow |
| [Installation](INSTALL.md) | Setup, upgrades, and checksums |
| [Security](SECURITY.md) | Protections, limits, and vulnerability reporting |
| [Privacy](PRIVACY.md) | Local data handling and cleanup |
| [FAQ](FAQ.md) | Common questions |
| [Changelog](CHANGELOG.md) | Release history |

## Free for individuals and teams

FewerOC is **proprietary freeware**, available without charge for personal,
professional, and commercial use. No subscription, account, or activation.
The [full license](LICENSE.txt) explains the limits on redistribution and
competing products. The runtime file contains a short license notice.

## Feedback

Tried FewerOC? Share your OpenCode version, model, workload type, and observed
results through [GitHub Issues](https://github.com/DanielStrandt/FewerOC/issues).
If it helps your work, consider starring the repository so others can find it.

[⬇ Download FewerOC v1.5.0](https://github.com/DanielStrandt/FewerOC/releases/download/v1.5.0/feweroc.js)

*FewerOC is an independent product and is not affiliated with or endorsed by
OpenCode or any model provider.*
