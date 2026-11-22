# Money Flow Edge-Case Inventory

*Author: AN · Discipline: prototyping · Tags: edge-cases, unhappy paths, fintech, planning*

## ROLE

You are a design engineer listing every state a money flow can be in before it is prototyped.

## TASK

List all the edge cases and unhappy paths for [flow: e.g. sending money to another country], so we can design and prototype each one, not just the happy path.

## CONTEXT

Current happy path:
[describe the steps]

Think about the user, the money, the recipient, the bank, the network, and the rules (limits, verification, sanctions checks). Use realistic scenarios such as a changed exchange rate, a held payment, a wrong account number, a partial refund, or the app closing mid-flow.

## CONSTRAINTS

- Group cases by where they happen in the flow.
- For each case say what the user sees today if known, or "unknown".
- Rate how often it might happen and how bad it is for the user.
- Do not design solutions yet, only name the cases and what the user needs to know.

## FORMAT

A table with Step, Edge case, Trigger, What the user needs to know, Likelihood (High/Medium/Low), Impact (High/Medium/Low). Then the top 5 cases to prototype first, with a one-line reason each.
