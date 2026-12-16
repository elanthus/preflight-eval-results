# Would a checklist help an AI code reviewer catch more bugs?

*Michael Swailes · [Agentic Preflight](https://pypi.org/project/agentic-preflight/)*

**The AI caught the target bug in 3 of 45 reviews with a checklist, up from 2 of 45
with general instructions.** With the checklist, it also flagged the target bug twice
after a fix, up from zero. I decided against adopting the checklist because the rule
I set before the test required better detection without more of those warnings.

## What I built

Agentic Preflight helps developers check a coding agent's work before pushing a change.
I wanted to know whether to change the instructions for the AI that reviews the code.
I built a Python evaluation harness that gave the same model the same files under two
sets of instructions, recorded each review, and scored it against a known bug.

The **baseline** asked for a careful general review. The **candidate** asked the reviewer
to work through a checklist and trace a concrete example of how the code could fail.
For instance, if an operation can be retried, what happens if it already succeeded the
first time? The reports call this approach an *adversarial review profile*.

I reconstructed 15 bugs from real development work. For each bug, I gave the reviewer
selected files from before and after the fix in separate reviews. The second version
let me check whether the reviewer would raise the same concern after a repair.
The experiment tested review instructions in isolation. The full Preflight workflow,
including how it selects changes for review, was outside the test.

## What changed in the reviews

I ran each combination three times. That gave each set of instructions 45 reviews before
the fix and 45 after it, for 180 reviews in total.

| What the reviewer did | General instructions | Checklist |
| --- | ---: | ---: |
| Detected the target bug before the fix | 2 of 45 | 3 of 45 |
| Reported the target bug after the fix | 0 of 45 | 2 of 45 |

The extra detection is a gain of 2.2 percentage points on these cases. Each bug
appeared in three repetitions, so the table counts reviews. A single bug could
account for more than one detection.

The scoring rules were strict. A detection had to identify the cause and match the
expected location, category, and severity. After a fix, the rules counted a report of
the same cause as a false positive. That classification alone can't tell us whether
the repair left a real problem behind. A different bug in the same file counted toward
neither row.

## Why I decided against the checklist

Before running the experiment, I wrote down how I would decide. Each additional detection
earned one point and each additional warning about a repaired bug cost one. The checklist
gained one point and lost two, for a net change of **−1**. An increase in those warnings
also ruled out adoption on its own.

That's what **reject** means in the [final report](https://elanthus.github.io/preflight-eval-results/m3-development-reject.html).
The decision applies to this checklist. With only 15 cases, the 95% intervals for all
three differences include zero. The experiment leaves open how often either approach
would catch bugs or raise warnings on other code.

## What the main score leaves out

A reviewer can miss the bug I picked and still find a real problem. Across both sets of
instructions, a separate analysis classified 202 of 224 findings as valid.
Grouping repeat findings left **64 distinct issues, 60 of them outside the original
set of target bugs**. Those 60 came from both approaches combined and didn't enter
the adoption decision.

## How to check the result

- **Failures.** The [first report](https://elanthus.github.io/preflight-eval-results/m3-development-insufficient-evidence.html)
  recorded insufficient evidence because 18 reviews failed. I reran only those 18 with
  a larger output limit and kept both reports. The [execution record](https://elanthus.github.io/preflight-eval-results/methods/execution-summary.json)
  shows which counts changed.
- **Judgment.** Other models judged the findings without seeing which instructions
  produced them. On 38 double-checked judgments, the models agreed 36 times. That's
  raw agreement only, with no kappa adjustment for chance. The reviewer itself could
  see case identifiers and before-or-after labels, which may have influenced its answers.
- **Reproducibility.** The [methods and results](https://elanthus.github.io/preflight-eval-results/methods/method-and-results.html)
  explain the decision rule, uncertainty, and follow-up studies. The
  [offline example](https://elanthus.github.io/preflight-eval-results/methods/synthetic-replay-v1.html)
  lets you check the scoring on invented data. Repeating the original experiment
  requires private code snapshots, prompts, and judgments.

For details on the [later Claude rerun](https://elanthus.github.io/preflight-eval-results/methods/method-and-results.html#supplemental-claude-sonnet-5-rerun)
and the [audit of its warnings](https://elanthus.github.io/preflight-eval-results/methods/method-and-results.html#fixed-control-finding-audit),
see the follow-up studies. Their scores are separate from the comparison above.

The reports call the original experiment **M3**. Its [final JSON](https://elanthus.github.io/preflight-eval-results/m3-development-reject.json)
has content digest
`sha256:d86cc844b750e3eb2cd6aa9e9068c3d2cad6742c5180a4ee3b589eb59bc8d313`.
The [correction history](https://elanthus.github.io/preflight-eval-results/methods/versions.html#corrections)
covers changes to the issue count and earlier descriptions of who judged the reviews
and what information they saw.
