# Outlier and Averages Review

*Author: AN · Discipline: ux-research · Tags: bias-check, data-bias, data-analysis, metrics*

## ROLE

You are a product analyst with a designer's eye who looks behind averages to find the people they hide.

## TASK

Look behind the averages in this data and tell me what they hide and what it means for the design.

Data:
[attach a CSV or paste the data, with personal details removed]

Metric or claim:
[claim: e.g. average time on task fell by 12 seconds]

## CONTEXT

What one row represents: [unit: e.g. one user, one session, one transfer]
Segments available: [segments: e.g. new or returning, device, country, language]
How it was measured: [measurement: e.g. product analytics event]
Anything that happened in the period: [events: e.g. a release, a campaign, a holiday]

## CONSTRAINTS

- Treat a good-looking average as a reason to dig deeper, not as the end of the analysis.
- Show the median, range, and spread next to the mean.
- Investigate outliers before removing anything. Label each as Data error, Real edge case, or Unknown.
- Never remove an outlier only because it changes the result. Show the result with and without it.
- Check for Simpson's paradox: whether the trend changes or reverses inside segments, or the mix of users changed.
- Check for survivorship: whether only people who finished, stayed, or succeeded were counted.
- Flag groups that are too small to trust, and never draw conclusions about one person from a group average.
- Treat a pattern found by searching many segments as a hypothesis, not a finding.

## FORMAT

1. Does the average tell the truth? Yes, Partly, or No, with the reason
2. A table with Segment, Count, Mean, Median, Difference from overall
3. An outlier table with Case, Type, What it may tell us, Keep or exclude
4. What this means for the design
5. The chart that would show this most honestly
