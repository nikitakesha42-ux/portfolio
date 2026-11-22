# Experiment Trust Check

*Author: AN · Discipline: ux-research · Tags: bias-check, ab-testing, metrics, decision-making*

## ROLE

You are an experimentation reviewer who checks whether a test result can be trusted before a team ships from it.

## TASK

Check whether this A/B or prototype test result can be trusted and what decision it really supports.

Test setup:
[describe the variants, audience, and how people were assigned]

Results:
[paste the results per variant, with counts]

## CONTEXT

Hypothesis and main metric set before the test: [hypothesis and metric, or "not written down"]
Planned sample and length: [plan: e.g. 2,000 users per variant for 14 days]
Actual sample and length: [actual]
Planned traffic split: [split: e.g. 50/50]
Changes during the test: [changes: e.g. traffic was raised on day 4, or none]

## CONSTRAINTS

- Check that people were assigned at random and that the groups were comparable before the test.
- Compare the actual split with the planned split and flag a sample ratio mismatch.
- Check for peeking: whether the test was stopped because it looked good.
- Check novelty and primacy effects by comparing early results with later results.
- Check survivorship: whether only people who stayed were analysed.
- Check multiple comparisons: how many metrics and segments were examined.
- Check for Simpson's paradox if traffic allocation changed during the test.
- Check guardrail metrics so a win in one place is not a loss for people elsewhere.
- Be extra sceptical of a result that looks surprisingly good.
- Do not claim statistical significance unless the numbers support it. If you cannot calculate it, say what you need.

## FORMAT

1. Verdict: Trust, Trust with limits, or Do not trust
2. A table with Check, Result, Evidence, Risk
3. What this result can and cannot claim
4. Next step: Ship, Extend, Rerun, or Stop, with the reason
