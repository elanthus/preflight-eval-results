# Evaluating AI code review instructions for Agentic Preflight

*Michael Swailes · [Read the case study](https://elanthus.github.io/preflight-eval-results/)*

[Agentic Preflight](https://github.com/elanthus/agentic-preflight) helps developers check a
coding agent's work before a push. I built a Python evaluation harness to answer one
question about its review step. Would an AI reviewer catch more bugs if I gave it a
checklist of ways code can fail?

I compared the existing general instructions with a checklist that asked the same model
to trace concrete failure scenarios. I used 15 bugs from my own work, provided files from
before and after each fix, and ran each review three times. That made 180 reviews.
The experiment isolated the instructions from the rest of Preflight's workflow.

| What the reviewer did | General instructions | Checklist |
| --- | ---: | ---: |
| Detected the target bug before the fix | 2 of 45 | 3 of 45 |
| Reported the target bug after the fix | 0 of 45 | 2 of 45 |

**The checklist scored one more detection in 45 reviews.** It also produced two more
warnings about the target bug after a fix. My scoring rule counted each such warning
as a false positive, even though the score alone can't establish whether the fix was
complete. The net change was one extra detection minus two extra warnings, or **−1**.

Before testing, I decided to **reject** the checklist if the net change was zero or
negative, or if warnings about repaired bugs increased. Both happened here. Either
alone would have been enough.

Adoption required at least nine extra points in 45 comparisons and no increase in
those warnings, among other conditions. Even without the warnings, one extra detection
would have fallen short. With only 15 cases, the results leave considerable uncertainty
about how either approach would perform on other code.

## What the primary metric missed

A reviewer could miss the target bug and still find a different problem.
Across both strategies, [AI judges](methods/method-and-results.md#adjudication-record) classified 202 of 224 findings as valid.
After grouping repeated findings, [64 distinct issues remained](m3-development-reject.md#exploratory-valid-issue-discovery).
Of those, 60 fell outside the original set of target bugs.

These counts reflect model judgments. They combine both strategies and did not affect the decision to reject the checklist.

## Explore the results

- [Case study](index.md) explains the design and what the score misses.
- [Methods and results](methods/method-and-results.md) covers the decision rule,
  uncertainty, model-based judging, and follow-up studies. The judges saw masked
  inputs, but the reviewer could see case and snapshot labels.
- [Initial report](m3-development-insufficient-evidence.md) records 18 failed reviews.
  The [execution summary](methods/execution-summary.json) shows how I recovered them.
  The [final report](m3-development-reject.md) and [underlying counts](m3-development-reject.json)
  cover all 180 reviews. The reports call this experiment **M3**.
- [Method versions and corrections](methods/versions.md) documents the history of
  the reports and the changes to reviewer inputs after M3.

I also tried a revised checklist through Preflight's review workflow. That study
halted before it produced a complete comparison. The planned [M3 v2 rerun](methods/versions.md)
would instead use the original checklist with snapshot labels removed.

## Reproduce the example

The public example runs the scorer and statistics code on two fictional cases without
calling a model. You can reproduce its output exactly. The historical experiment requires
private code snapshots, prompts, and judgments.

Install Python 3.12 or 3.13 and [uv](https://docs.astral.sh/uv/getting-started/installation/).
From a clone of this repository, run the following commands.

```sh
uv sync --locked --all-groups
uv run --locked preflight-eval-reference --out replay-output --check examples/synthetic-v1/expected.json
```

The example contains 16 scripted reviews. The candidate gains two detections and two
warnings after repair, for a net change of zero. All judgments, timing, usage, costs,
and source identifiers are invented. The [replay guide](methods/synthetic-replay-v1.md)
shows the calculation by hand.

The command checks the report against the expected bytes before writing
`replay-output/report.json` and `replay-output/SHA256SUMS`. A mismatch exits with status 2.
The expected report has this SHA-256 hash.

```text
e90b359a8ee7df5416d2183acceab8766ffce55a5760dd81b9e93dd07fe1d596
```

## Inspect and validate the implementation

The CLI runs the example. The [Python library](src/preflight_evals/) exposes the
components that prepare, execute, score, and summarize reviews.

| Modules | What they do |
| --- | --- |
| `bundle`, `request_contract`, `leakage` | Build reviewer inputs and check them for information that could give away the answer |
| `adapter`, `execution` | Record the plan, run reviews with resource limits, and track retries and recovery |
| `adjudicate`, `score` | Record judgments and score each review against the target bug |
| `statistics`, `report` | Compare paired results, estimate uncertainty, and check what the aggregate reports disclose |

```sh
uv run --locked ruff check .
uv run --locked mypy
uv run --locked pytest -q
uv run --locked python scripts/check_source_manifest.py
uv run --locked python scripts/verify_distribution.py
```

[CI](.github/workflows/ci.yml) runs these checks on Linux with Python 3.12 and 3.13.
It also installs the wheel outside the checkout and reruns the example. Adapter tests
check subprocess input, restricted environments, timeouts, output limits, and label
rejection locally. They make no provider calls and can't measure live performance.

The [source manifest](source-manifest.json) records the original library revision,
file hashes, and [changes to the public implementation](methods/public-review-repairs.md).
It also lists replay inputs, expected output, packaging checks, and regression tests.
The checker detects accidental changes. It can't authenticate files if someone changes
the manifest along with them.

## Evidence

The [dogfooding records](evidence/dogfooding/) cover my own use of Preflight across
four repositories. I saved excerpts from pull request descriptions when I classified
them. The table counts pull requests that recorded use or a finding. It cannot
measure adoption by other developers.

| Period in 2026 | Pull requests opened | Recorded use | Recorded a concrete finding |
| --- | ---: | ---: | ---: |
| [Aug 3–17](evidence/dogfooding/dogfooding-case-study-evidence.json) | 167 | 122 | 24 |
| [Aug 18–Sep 6](evidence/dogfooding/dogfooding-follow-up-2026-09-06-evidence.json) | 257 | 201 | 40 |

The [two-week dogfooding study](https://github.com/elanthus/agentic-preflight/blob/main/docs/dogfooding-case-study.md)
explains the first period. Which findings became evaluation cases remains private.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
