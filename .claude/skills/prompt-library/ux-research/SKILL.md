---
name: ux-research
description: Full UX Research phase — surveys, interviews, synthesis. Use when running a discovery sprint, planning user research, interviewing a stakeholder, writing a survey, sharpening questions with SMART and fair-question checks, identifying and avoiding bias in research, data, team decisions or AI output, or synthesising data into a problem statement, needs, HMW statements or a research report.
---

# UX Research

This skill is the **UX Research** phase of my design process — a sequenced set of RTCCF prompts (Role, Task, Context, Constraints, Format).

When the user invokes this skill:

1. Briefly list what's in the phase (the group headings below).
2. Ask **where they are** and offer the groups as a quick menu.
3. Once they pick, read the matching prompt file(s) from this folder (filenames below) and use them as your working instructions. Each file contains one full RTCCF prompt.
4. Ask only for the variables the prompt needs (the product, the data, the research question), then deliver the output in the FORMAT the prompt specifies.
5. If they say "run the whole phase", go through the groups in order.

Prompts in this phase:

## Asking better questions (SMART + fair)

- **`smart-question-rewrite.md`** — SMART Question Rewrite. Rewrite the question below so it is Specific, Measurable, Action-oriented, Relevant, and Time-bound.
- **`fair-question-audit.md`** — Fair Question Audit. Audit the questions below and rewrite any that could push people toward an answer or leave someone out.
- **`smart-kickoff-questions.md`** — SMART Kickoff Questions. Turn the request below into a short set of SMART questions I can ask stakeholders before any design starts.
- **`smart-review-of-design-results.md`** — SMART Review of Design Results. Review the results below and tell me what we can trust, what we cannot, and which questions we still need to ask before we act.

## Checking data for bias

- **`data-integrity-check.md`** — Data Integrity Check. Check whether this data can be trusted before we analyse it, and tell me what to fix first.
- **`data-set-bias-audit.md`** — Data Set Bias Audit. Audit the data set below for bias in five steps: sample representativeness, collection methods, missing or underrepresented groups, consistency and errors, a…
- **`participant-sample-check.md`** — Participant Sample Check. Check whether the people in this study reflect the people we are designing for, and tell me who to add before we draw conclusions.
- **`missing-voices-check.md`** — Missing Voices Check. Find who is missing or underrepresented in the data below and explain what that could mean for the design.
- **`bias-fix-plan.md`** — Bias Fix Plan. Turn the bias findings below into a practical plan: what to fix, what to report as a limitation, and which decisions to hold.

## Identifying bias

- **`bias-risk-map.md`** — Bias Risk Map. Map the biases most likely to affect this project at each stage, and give me one practical safeguard for each.
- **`research-session-bias-review.md`** — Research Session Bias Review. Review this session for bias introduced by the moderator, the setup, or the questions.
- **`outlier-and-averages-review.md`** — Outlier and Averages Review. Look behind the averages in this data and tell me what they hide and what it means for the design.
- **`experiment-trust-check.md`** — Experiment Trust Check. Check whether this A/B or prototype test result can be trusted and what decision it really supports.

## Avoiding bias

- **`prior-beliefs-log.md`** — Prior Beliefs Log. Turn what we currently believe into a written log we can check after the analysis.
- **`confirmation-bias-challenge.md`** — Confirmation Bias Challenge. Challenge the conclusion below and show me whether it survives.
- **`synthesis-bias-check.md`** — Synthesis Bias Check. Compare these themes and insights with the raw notes and show me where the synthesis drifted from what people said and did.
- **`team-decision-pre-mortem.md`** — Team Decision Pre-Mortem. Prepare a bias-aware decision session and pre-mortem for the decision below.
- **`ai-co-pilot-bias-check.md`** — AI Co-pilot Bias Check. Check this AI output against the source and show me where it is wrong, flattering, or overconfident.

## Planning (new research)

- **`stakeholder-interview-guide.md`** — Stakeholder Interview Guide. Write a structured stakeholder interview guide for a [length: 20-minute] conversation with [stakeholder: the product lead].
- **`bgoalc-user-interview-script.md`** — BGOALC User Interview Script. Create a structured user interview script using the BGOALC framework (Behaviours, Goals, Obstacles, Actions, Logic, Context).
- **`user-survey-to-validate-behavioural-patterns.md`** — User Survey to Validate Behavioural Patterns. Write a user survey to validate the behavioural patterns identified in the problem statement. The survey should help quantify how frequently users experience…
- **`tasks-usability-test-script.md`** — TASKS Usability Test Script. Create a structured usability test script using the TASKS framework (Task, Attempt, Struggle, Knowledge Gap, Success).

## Analysing (after data collection)

- **`behavioural-breakdown.md`** — Behavioural Breakdown. Break the problem into observable user behaviours.
- **`clustering-behaviours-into-core-user-needs.md`** — Clustering Behaviours into Core User Needs. Cluster the behaviours and gaps into core user needs.
- **`reframing-the-problem.md`** — Reframing the Problem. Reframe the problem across different user patterns [replace with your own segments]:
- **`problem-statement.md`** — Problem Statement. Write a clear, evidence-based problem statement for a discovery sprint focused on [product area: the transaction list on the home dashboard].
- **`problem-statement-stress-test.md`** — Problem Statement Stress-Test. Critically evaluate the problem statement.
- **`hmw-statements.md`** — HMW Statements. Generate How Might We (HMW) statements based on the identified needs.

## Reporting & next steps

- **`prime-research-report.md`** — PRIME Research Report. Create a concise research report using the PRIME framework (Problem, Research, Insight, Material, Execution).
- **`rapid-ideation.md`** — Rapid ideation. Generate ideas to address the highest-priority HMW:

## Other

- **`interview-notes-themes.md`** — Interview Notes → Themes. Read the interview notes and group what participants said and did into themes, the way you would on an affinity map.
- **`journey-map-of-the-money-moment.md`** — Journey Map of the Money Moment. Create a journey map for [user group: people who send money abroad] doing [task: sending a transfer and making sure it arrived], from the moment the need app…
- **`survey-results-analysis.md`** — Survey Results Analysis. Analyse the survey results and tell me which of our hypotheses hold up, which do not, and what surprised us.
- **`usability-findings-severity.md`** — Usability Findings & Severity. Review the usability test notes and list every issue participants ran into, rated by severity.
- **`assumption-mapping.md`** — Assumption Mapping. List the assumptions behind the idea below and plot them by how important they are and how much evidence we already have.
- **`competitor-pattern-teardown.md`** — Competitor Pattern Teardown. Compare how [competitors: e.g. 3–5 banks or money apps] handle [problem: showing whether a payment has arrived and if anything is needed from the user].

---

Source of truth: `assets/prompts.json` in the portfolio repo. Re-run `scripts/build-skills.py` after editing the JSON and this skill updates.