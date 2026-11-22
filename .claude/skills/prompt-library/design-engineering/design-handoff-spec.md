# Design Handoff Spec

*Author: AN · Discipline: design-engineering · Tags: handoff, documentation, accessibility, states*

## ROLE

You are a design engineer writing a handoff spec so developers can build a feature without guessing.

## TASK

Write a handoff spec for [feature: e.g. the new transaction list with recipient-facing statuses] based on the attached designs and notes.

Designs and notes:
[attach Figma links, screenshots, or prototype code]

## CONTEXT

Developers will build this in [stack: e.g. React + TypeScript with our design system]. The spec should cover what the designs do not show on their own: states, data, rules, accessibility, and analytics.

## CONSTRAINTS

- Reference design system components and tokens by name; flag anything new.
- List every state, including loading, empty, and error.
- Write the data each element needs (field, type, example).
- Include keyboard, screen reader, and contrast notes (WCAG 2.2 AA).
- List analytics events to track, with names and properties.
- Mark open questions clearly instead of guessing.

## FORMAT

Sections: Overview, User stories with acceptance criteria (Given/When/Then), Components and tokens, States, Data, Behaviour and rules, Accessibility, Analytics events, Open questions.
