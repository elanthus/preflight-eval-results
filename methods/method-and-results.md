# How I evaluated two sets of AI code review instructions

The [case study](https://elanthus.github.io/preflight-eval-results/) explains why I decided
against adopting the checklist. This page shows how I scored the reviews, what went
wrong during the run, and which results belong to later studies.

## M3 result

In the 15-case experiment called **M3**, the reviewer scored one more detection of the
target bug and raised two more warnings after a fix with the checklist. The table compares
the checklist (*candidate*) with general instructions (*baseline*). Each difference is
candidate minus baseline. The intervals are in percentage points.

| Outcome | Difference in counts | Difference in percentage points | 95% interval |
| --- | ---: | ---: | ---: |
| Detections before a fix | 3 − 2 = +1 | +2.2 | −11.1 to +15.6 |
| Warnings about the same bug after a fix | 2 − 0 = +2 | +4.4 | 0.0 to +13.3 |
| Net change, detections minus warnings | +1 − 2 = −1 | −2.2 | −13.3 to +6.7 |

Each difference uses 45 paired comparisons as its denominator. The
[final report](https://elanthus.github.io/preflight-eval-results/m3-development-reject.html)
shows the differences. For the underlying counts, see `metrics.modes` in the
[report JSON](https://elanthus.github.io/preflight-eval-results/m3-development-reject.json).
In the entry with `mode` set to `primary`, `rates` gives each total and `discordance`
shows where the two approaches disagreed. Before the fix, only the checklist scored
in three pairs, only the baseline scored in two, and neither scored in 40.

## What the reviewer saw

I selected 15 development cases from bugs found during my own use of Agentic Preflight.
For each case, I reconstructed two versions of the relevant files. The reports call
the version with the target bug *vulnerable* and the version after repair *fixed*.
The term “vulnerable” covers ordinary software defects as well as security issues.

The harness sent the files directly to the same reviewer (OpenAI `gpt-5.4`).
The baseline used the existing general review instructions. The
candidate asked the reviewer to examine specific failure modes and trace an example
through the code before reporting it. The experiment bypassed Preflight's branch
review workflow. The reviewer could see case identifiers and labels indicating
whether the files came from before or after a fix. Those labels could have influenced
the reviews.

The implementation pinned in the [source manifest](https://elanthus.github.io/preflight-eval-results/source-manifest.json)
uses opaque request identifiers and checks the harness text for labels. M3 used the
earlier format. See [method versions and corrections](https://elanthus.github.io/preflight-eval-results/methods/versions.html#corrections)
for the changes to the published account.

I fixed the cases, instructions, model settings, output format, retry policy, environment,
and analysis plan before starting. The harness interleaved the reviews in random order.
Each case had two versions, two sets of instructions, and three repetitions, giving
12 reviews per case and 180 planned reviews.

## What counted as a detection

Each case had one target bug. Other models judged whether a finding described its cause.
Each review could contribute at most one outcome to the score for its version.

- **Before the fix**, the reviewer had to identify the cause and meet the requirements
  for file, location, category, and severity. A correct description of the cause alone
  could fall short of the scoring rule.
- **After the fix**, a finding that described the same cause counted as a
  *fixed-control false positive*. The rule assumed the repair worked. A match alone
  doesn't establish that the code disproves the claim.
- **Other issues** went into a separate analysis, even when they were valid.

For example, imagine a retry that can charge a customer twice. A review that correctly
identifies that risk and meets the other criteria scores a detection. Repeating the
claim on the repaired version counts against the score. Finding an unrelated rounding
error on either version leaves the main score unchanged. This example is fictional.

## Frozen M3 decision rule

I set the criteria before running the reviews. The net score gives one point for a
detection and subtracts one for a warning about the target bug after repair. A gain
of nine points across 45 comparisons corresponds to 20 percentage points. I chose
that as the smallest improvement worth adopting. It doesn't measure how small an
effect the experiment could reliably detect.

The original analysis plan specified the following rule.

> `adopt` requires all 180 planned records to be terminal successes, candidate vulnerable
> lift to be positive in at least two of three repetition strata, at least nine additional
> net useful outcomes, no increase in candidate fixed-control false positives, and a
> strictly positive lower bound for the paired 95% net-useful-lift interval.
>
> `revise` applies when the net-useful point estimate is positive without satisfying every
> adoption criterion and fixed-control false positives do not increase.
>
> `reject` applies when net useful lift is non-positive or fixed-control false positives
> increase.
>
> `insufficient evidence` overrides those labels if any planned run is unresolved, the
> frozen invariant set changes, blinding fails, or adjudication remains incomplete.

The [final report](https://elanthus.github.io/preflight-eval-results/m3-development-reject.html)
records **reject**. The net change was negative and warnings after repair increased.
Either condition triggered the rule. The detection and net intervals span zero.
The interval for the increase in warnings starts at zero and ends at 13.3 percentage
points. The baseline raised no warnings about the target bug after repair, so
resampling these cases could never produce a decrease in those warnings.

To calculate the intervals, I resampled the 15 cases 100,000 times with replacement,
keeping both versions, both instructions, and all repetitions of each case together.
Counting 180 reviews as independent observations would ignore the shared code within
a case. The intervals use the 2.5th and 97.5th percentiles (nearest rank, NumPy
`PCG64`, seed `2026081802`).

## Why there are two M3 reports

The [initial report](https://elanthus.github.io/preflight-eval-results/m3-development-insufficient-evidence.html)
recorded **insufficient evidence**. Of 180 planned reviews, 162 succeeded, 13 exceeded
the output limit, and five still returned invalid output after a retry. The protocol
prohibited dropping failures or counting them as reviews with no findings.

I froze a separate recovery plan and reran just the 18 failures. A later version of
the harness captured larger outputs. The cases, order assignments, profiles, prompt,
schema, model settings, tool access, retry policy, price assumptions, and environment
lock stayed the same. All 18 succeeded. The final report discloses this deviation and
combines those results with the original 162. The [execution summary](https://elanthus.github.io/preflight-eval-results/methods/execution-summary.json)
records 195 provider attempts in the first run, including retries, and 18 in recovery.
The provider supplied no token usage or actual charges. The $940.90 figure in the report
is a budget ceiling.

## Adjudication record

The plan originally assigned judging to people. I authorized models to do that work.
The recorded labels identify their roles but don't establish exact model versions.

- `Claude Sonnet` judged 188 findings in the first run and 36 in recovery.
- `Nemotron Ultra` checked 38 preselected judgments from the first run and agreed on
  36 (94.74% raw agreement). `Fable 5` resolved the two disagreements. There was no
  second check on the recovery judgments.
- The judges couldn't see which instructions produced a finding or the snapshot label.

An earlier write-up also described scoring by cause alone as available. The public
library still requires the location, category, and severity checks for a detection.
Changing that rule would require a separate comparison.

## Exploratory issue discovery

The broader analysis asked how many findings appeared valid across both approaches.
The analysis classified 202 of 224 findings as valid and 22 as false positives.
The 22 include the two warnings about the target bug after repair, which this
analysis also counted as false positives by rule.

Of the 202 valid findings, 12 matched the target bugs and 190 described additional
issues. Several findings can refer to one issue, and a match can fail the stricter
detection criteria above.
That explains why these counts differ from the five reviews that scored detections.

Grouping repeat findings left **64 distinct issues, 60 of them outside the original
set of target bugs**. On repaired files, the analysis classified 53 of 55 checklist
findings and 47 of 55 baseline findings as valid. This counts all findings on those
files. The main score for repaired files counts only reviews that raised the target
concern again. The two measures can move in different directions.

The [correction history](https://elanthus.github.io/preflight-eval-results/methods/versions.html#corrections)
explains the revision from 63 to 64. The M3 final report's content digest is
`sha256:d86cc844b750e3eb2cd6aa9e9068c3d2cad6742c5180a4ee3b589eb59bc8d313`.
It covers the M3 report only. The later analyses below had separate records.

## Follow-up studies

### M3.1 result

M3 excluded seven reserved cases. According to the operator's record, M3.1 combined
them with the 15 development cases and scored 264 existing reviews. GPT-5.4 and Claude
Opus judged the findings. Two judgments remained unresolved. The candidate had three
fewer warnings about repaired bugs in 66 comparisons, but detection and net change
remained undefined. The analysis withheld the intervals used for the decision and
recorded **insufficient evidence**. The public repository has no combined M3.1 report
with which to verify these figures.

### Supplemental Claude Sonnet 5 rerun

I repeated the 180-review plan with `claude-sonnet-5` through Claude Code to check
whether the harness could capture usage and cost. It retained 179 completed reviews.
For one candidate review before a fix, the provider finished but the harness failed to
save the trace. I skipped a retry to avoid a possible duplicate charge.

This rerun used a different model and a simpler descriptive measure. A review counted
as positive if it raised **any** issue. The table treats every positive before repair
as a hit and every positive after repair as a false alarm, even for a real unrelated
bug. It counts the missing review as a miss. These figures can't be compared directly
with M3's target bug scores or the percentage of individual findings judged valid.

| Profile | Precision | Recall | F1 | TP / FP / FN / TN |
| --- | ---: | ---: | ---: | ---: |
| Baseline | 56.06% | 82.22% | 66.67% | 37 / 29 / 8 / 16 |
| Candidate | 60.66% | 82.22% | 69.81% | 37 / 24 / 8 / 21 |
| Combined | 58.27% | 82.22% | 68.20% | 74 / 53 / 16 / 37 |

The last column lists true positives, false positives, false negatives, and true
negatives in that order.

Claude Code reported **$78.57**, a lower bound on the rerun's cost. The 179 completed reviews
accounted for $78.35 and an invalid response before a successful retry added $0.22.
The missing trace also lost the cost and usage of that request. The 180 attempts with
billing data used 11,285,403 input tokens (5,855,131 cached) and 3,354,730 output tokens.
M3's own cost remains unknown.

### Fixed-control finding audit

How often did the rerun find a real issue after a fix? Of the 53 reviews that raised a
concern after repair, 42 contained at least one finding the audit judged valid. The
other 11 contained only invalid claims.

The audit classified 50 of 66 findings as valid (75.76%), 16 as invalid, and none as
unresolved. The baseline accounted for 27 valid findings out of 35 (77.14%) and the
checklist for 23 out of 31 (74.19%). Grouping repeat findings within each case left
28 distinct issues. These results apply only to the Claude rerun.

The audit record describes separate passes through masked packets by `Luna` and
`Terra`, with `Terra` resolving disagreements. These are model labels, not independently
verified exact model versions. The record does not independently establish actor
independence or complete blinding. The private audit summary has digest
`sha256:b34883a22f5d6c1c5a0231e9a324b44cab761283a65263bdf01041b29862b3bc`.
The estimated list price of the packets and decisions was $0.60 ($0.03 for Luna and
$0.57 for Terra). This estimate excludes system prompts, reasoning tokens, caching,
and platform overhead. Actual charges are unknown.

The 28 issues informed a later scoring dataset called Gold 2.0. It records whether
each issue is present, absent, or unverified in each version of the code. Version 2.0
of the aggregate report excludes unverified pairs from the additional discovery
metrics. This lets a real issue on repaired code earn credit in a separate analysis
while preserving the original M3 score.
