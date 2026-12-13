# Clinical informaticist

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When a department wants to reuse another clinic’s pre-visit workflow, I want to fit it to how our staff document care so they can trust the result without maintaining a second process.

## Supporting jobs

1. Observe who prepares the chart, when information arrives, and where someone takes responsibility for the draft.
2. Match each required fact to a local source and identify exceptions such as unsigned notes or outside records.
3. Try the workflow with frontline staff and revise the timing or handoff if it creates an extra queue.

## Current alternatives and concerns

I can build a local template and teach staff which fields to check. These conventions often live in training materials that another department never sees.

Two departments may use the same label for different events. A summary generated before reconciliation may already be stale by the visit.

## How CAS could help

- [Clinical context](../README.md#2-clinical-context) could make source, freshness, and missing-data expectations visible before local mapping begins.
- [Execution and workflows](../README.md#5-execution-and-workflows) could describe where preparation pauses for review and what happens if new information arrives.

## Possible objectives

- Reduce duplicate entry and manual lookups during preparation.
- Reduce drafts needing correction because the workflow selected the wrong source or time window.

## Handoff

I agree on meaning with the [clinician](clinician.md), then give the [integration engineer](integration-engineer.md) examples of acceptable and misleading source records.

## Interview question

Walk me through a recent rollout where two departments used the same field differently. Where did the difference surface?
