# Evaluation and quality assurance lead

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When a supplier recommends a new model, I want to determine which tasks improve and which regress so the release team can make a decision it can explain later.

## Supporting jobs

1. Collect representative cases, known failures, and examples on which reviewers disagree.
2. Define what counts as an acceptable result, including when the agent should decline a task.
3. Compare repeated runs under matched conditions, examine differences by scenario, and send disputed cases for review.

## Current alternatives and concerns

I can replay a folder of examples and ask clinicians to rate outputs in a spreadsheet. This is flexible when the team is still discovering what matters.

A single average can hide less common failures. Changing the dataset, scoring criteria, and model at once makes the cause of a difference hard to establish.

## How CAS could help

- [Evaluation and quality assurance](../README.md#8-evaluation-and-quality-assurance) could let the team reuse scenarios, expected outcomes, and regression checks across releases.
- [Observability and audit](../README.md#7-observability-and-audit) could tie observed results to the agent, model, and configuration used in each execution.

## Possible objectives

- Reduce time to reproduce a reported failure from the recorded conditions.
- Increase coverage of previously reported failure types while tracking unresolved reviewer disagreements.

## Handoff

I give the [clinical safety lead](clinical-safety-lead.md) case-level differences and uncertainties, and the [agent developer](agent-developer.md) a small example that demonstrates each regression.

## Interview question

Which result from your most recent evaluation changed the release decision, and who challenged it?
