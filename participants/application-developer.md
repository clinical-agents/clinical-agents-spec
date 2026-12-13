# Clinical application developer

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When a clinic adds a second agent to its inbox, I want staff to recognize what each draft proposes and control what happens next so they can use both without learning two review processes.

## Supporting jobs

1. Determine which content is provisional, what evidence to display, and which actions are available to this user.
2. Let the reviewer edit or decline the draft and make the scope of each approval clear.
3. Show what actually happened after submission and provide a way to resume interrupted work.

## Current alternatives and concerns

I can embed each supplier’s interface or build a separate screen per agent. An embedded screen is attractive when it already covers complicated exceptions.

A common button labelled Approve can mean save in one workflow and send in another. A late update can replace the text someone just reviewed.

## How CAS could help

- [Tools and interoperability](../README.md#3-tools-and-interoperability) could provide structured outputs the application can render alongside source references.
- [Execution and workflows](../README.md#5-execution-and-workflows) could distinguish waiting for review, cancellation, and completion so the interface reflects the state of the work.

## Possible objectives

- Reduce the effort to add a new agent to an existing review screen.
- Reduce cases where the action taken differs from the reviewer’s stated intent in usability tests.

## Handoff

I confirm action labels with the [clinician](clinician.md) and agree with the [runtime developer](runtime-developer.md) on what happens when a draft changes during review.

## Interview question

Show me the last time you needed a special review screen for one agent. Which decision did the existing screen fail to represent?
