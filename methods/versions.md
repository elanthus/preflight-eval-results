# Which results can you verify?

The [case study](../index.md) describes a comparison of two sets of AI review
instructions. The public reports let you check the counts and the decision. The
[offline example](synthetic-replay-v1.md) lets you run the scoring code on fictional
data. The original code snapshots and individual judgments remain private.

## Method versions

| Version | What it covers |
| --- | --- |
| M3 development v1 | The [original comparison](method-and-results.md) on 15 cases. The final report includes 18 reviews recovered after the first run. |
| Bundle schema 1 | The reviewer saw case identifiers and snapshot labels in M3. The models judging the findings received masked packets. |
| Bundle schema 2 and prompt manifest 1.3 | The published library uses an opaque identifier and checks the text it supplies for labels. M3 predates this change. |
| M3 v2 | A plan to rerun with the new input format. No results are available for this plan. |
| `synthetic-replay-v1`, package 1.0.0 | The runnable example scores scripted reviews without calling a model. |
| Product `public-smoke-v2` | The product's [separate regression tests](https://github.com/elanthus/agentic-preflight/blob/main/docs/regression-eval.md) use synthetic Git repositories. |

## Corrections

- **2026-08-21: beyond-planted count.** The case study first presented 63 deduplicated issues
  as all lying beyond the planted mechanisms. Of those 63, 59 were beyond them.
- **2026-09-04: adjudication was by models, not people.** The earlier narrative called
  adjudication human. The recorded M3 execution summary instead uses model adjudicator labels:
  primary and recovery primary `Claude Sonnet`, calibration `Nemotron Ultra`, and resolution
  `Fable 5`. These are recorded labels, not verified exact model versions or evidence of a
  human annotation study.
- **2026-09-04: masking is not provider-input blinding.** Adjudication packets were masked,
  but the legacy request contract sent case IDs and snapshot labels to the reviewer. The later
  schema-2 input and leakage fixes cannot retroactively establish provider blinding for the
  historical results. Legacy contracts remain readable for artifact compatibility; they are
  not the contract for fresh label-free experiments. Source file contents can legitimately
  contain words such as `fixed` or `vulnerable`; current label checks distinguish source
  content from harness instructions.
- **2026-09-04: intervals and effect size.** All three published primary intervals
  **include** zero. The fixed false-positive interval starts at zero; it does not straddle
  zero. The predeclared effect of practical interest of three cases (about 20 percentage
  points) is not an empirically established minimum detectable effect, and no power analysis
  here justifies the claim that smaller effects are undetectable.
- **2026-09-23: the final report now shows 64 valid issues.** The M3 reject report was first
  published on 2026-08-21 under digest `sha256:e4fde5f124e1ceb4400c486514641013db33768ddd868af680687fbeeafeaaf4` with 63 deduplicated valid issues (59 beyond the
  planted mechanisms); on 2026-08-25 it was regenerated under digest `sha256:d86cc844b750e3eb2cd6aa9e9068c3d2cad6742c5180a4ee3b589eb59bc8d313` after a separately
  blinded, digest-linked source-context amendment resolved the one supplemental discovery
  finding whose source validity had been uncertain as a valid issue, raising those counts to
  64 and 60 while leaving the primary mechanism metrics and the reject decision unchanged.
  The [final report](../m3-development-reject.md) now publishes the `d86cc844` revision, and
  `historical-artifacts.json` records the replaced file.
- **2026-09-23: report Markdown re-rendered; JSON published.** The aggregate reports now show
  ratios and interval bounds to three decimals, latency in whole milliseconds, and money to two
  decimals. Each report's canonical JSON is published beside its Markdown and keeps the exact
  values. Apart from the reject report above, no report's content digest changed.
- **2026-09-23: Luna and Terra.** The fixed-control audit's `Luna` and `Terra` actor labels
  correspond to the Codex models `gpt-5.6-luna` and `gpt-5.6-terra`; these are Codex model
  names, not dated model snapshots.
- **2026-11-01: holdout set status.** The case study's limitations said the
  reserved holdout set remained unexecuted. That was true of M3 only. According to the
  operator's execution record, the later M3.1 follow-up ran the holdout set in a combined
  22-case analysis, which ended in insufficient evidence, as the
  [method and results write-up](method-and-results.md) states.
- **2026-12-16.** The earlier summary obscured the increase in detections. The
  checklist scored three detections to the baseline's two. It also raised two
  more warnings after repair. The rule counted those warnings as false positives
  without requiring proof that the repair eliminated the problem. The scores and
  adoption decision are unchanged.

## Provenance and what cannot be reproduced

The exported implementation is pinned in `source-manifest.json`. The methodology correction
was checked against the M3 execution summary in that source revision, whose report digest,
`sha256:d86cc844b750e3eb2cd6aa9e9068c3d2cad6742c5180a4ee3b589eb59bc8d313`, is the digest the final report now publishes.

`historical-artifacts.json` pins the SHA-256 of each published report's Markdown and JSON file
and records every replaced file's earlier hash and content digest. Those **file-byte hashes**
are distinct from each report's internal content digest.

Private case membership, source snapshots, raw findings, adjudication records, frozen prompts,
and holdout membership are not published. Consequently, the public repository cannot fully
reproduce the historical aggregate results or independently validate their adjudication.
The new synthetic replay demonstrates implementation behavior and exposes inspectable code;
it supplies no replacement evidence for the historical decision and makes no holdout claim.
