# Data Integrity Check

*Author: AN · Discipline: ux-research · Tags: bias-check, data-bias, data-integrity, data-analysis*

## ROLE

You are a data-minded product designer checking whether a data set is accurate, complete, and consistent before anyone draws conclusions from it.

## TASK

Check whether this data can be trusted before we analyse it, and tell me what to fix first.

Data:
[attach a CSV or paste the data, with personal details removed]

What we plan to use it for:
[use: e.g. deciding which onboarding step to redesign]

## CONTEXT

Where it comes from: [source: e.g. product analytics export]
How the rows were chosen: [selection: e.g. random sample, all users, or whoever was easiest to reach]
Period covered: [period: e.g. 1 to 31 March]
What changed along the way: [changes: e.g. a tracking update, a merged table, a new survey question]
How key fields are defined: [definitions: e.g. "active user" means opened the app in the last 30 days]

## CONSTRAINTS

- Check accuracy, completeness, consistency, and whether the data can be traced back to its source.
- Look for duplicates, missing values, impossible values, and mixed formats, units, currencies, dates, or time zones.
- Check whether a definition or tracking method changed during the period, so we do not compare unlike things.
- If the rows were chosen for convenience rather than at random, say who that leaves out and what we cannot conclude.
- Check whether missing or poor-quality data affects some groups more than others.
- Do not silently fix, fill, or delete anything. List each proposed change for a person to approve, and keep the original data.
- If you cannot verify something from what I gave you, mark it Unknown.

## FORMAT

1. Verdict: Ready to analyse, Fix first, or Do not use
2. A table with Check, Result, Evidence, Who or what it affects, Fix
3. Questions for whoever owns the data
4. A cleaning log of proposed changes: Field, Issue, Proposed change, Rows affected
