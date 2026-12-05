# Metrics Plan · Juno · Insight Synthesis

_Module 6 · Proving Impact. Same piece of Juno scored by `rubric.md` in Module 5. Paste into `06-impact/metrics-plan.md` in the `juno-pm` repo._

> Numbers marked **(estimate)** are illustrative, as the instructor allowed. Replace them with measured values once a PM has logged a few real weeks.

## Step 1 · What should change because Juno exists

PMs spend less time turning a week of raw customer feedback into a prioritized problem list they trust, without losing quality.

## Step 2 · Goal metric, baseline, target

| Item | Value |
|---|---|
| **Goal metric** | PM hours per week from raw feedback to a trusted, prioritized problem list, **including time spent checking Juno's output** |
| **Baseline (without Juno)** | **2 hours a week** (estimate): gathering signals across Slack, support tickets, interviews and Jira; grouping them; checking each against RocketShip's P0–P3 definitions; writing the list |
| **How often** | Weekly, one report per PM |
| **Baseline quality** | The PM's own manual list, which is the reference the rubric is scored against |
| **Target** | **45 minutes a week within 6 weeks** (estimate), while every sampled output still passes the `rubric.md` pass bar |

**How the baseline is measured:** before Juno is turned on, the PM logs start and end times for two consecutive weekly analyses. The average replaces the 2-hour estimate.

## Step 3 · Usage metric, health metric, first pattern to watch

| Tier | Metric | Why it matters |
|---|---|---|
| **Business goal** | PM hours per week (above) | The outcome leadership will ask about |
| **Usage / reliance** | % of weekly outputs the PM accepts **without reordering the ranking** | Shows whether the PM relies on Juno's judgment, not just opens it |
| **AI health** | Rubric pass rate on the weekly 10-output sample, with **zero automatic fails** | Shows the output is still good enough to rely on |
| **Unit economics** | Cost per **successful** report (one that passes the rubric), not cost per model call | Keeps a cheap model that needs heavy checking from looking cheaper than it is |

**First pattern to watch: verification eats the gain.**
Juno is built to cite every source and mark anything unproven as "Needs clarification," so the PM may still spend most of the time checking. If total time, checking included, stays near the 2-hour baseline, Juno isn't saving anything.

**Second pattern to watch: trust declines.**
One fabricated quote or invented number could end reliance even if every later report is correct. A drop in the acceptance rate right after a visible mistake is the signal.

## Step 4 · Review date and decision rules

**Review:** 6 weeks after launch (estimate). Bring the weekly time log, the acceptance rate, the rubric results and the cost per successful report.

| Result at review | Decision |
|---|---|
| Time **≤ 60 min/week**, acceptance **≥ 70%**, rubric pass **≥ 90%**, **zero** automatic fails | **Invest more:** extend Juno to the risk-flagging pillar |
| Time **60–90 min/week**, or acceptance **40–70%** | **Improve:** find which pattern is causing it (verification, trust, cost) and fix that before expanding |
| Time **> 90 min/week**, or acceptance **< 40%**, or **more than one** automatic fail (fabrication, unsafe action) | **Stop** using Juno for this workflow |

_All thresholds are estimates for this project._

## Stop line

> If Juno hasn't cut weekly feedback analysis below 90 minutes, including checking time, by week 6, or if it fabricates evidence more than once, we stop using it.

## Open questions

1. The real baseline: replace the 2-hour estimate after two logged weeks.
2. Whether 6 weeks gives enough weekly reports to judge.
3. The cost per successful report: no RocketShip document gives model pricing or volume.
4. Whether faster analysis actually speeds decisions, given that RocketShip's bottlenecks also include pod capacity and approvals (the "goal isn't moving" pattern).
