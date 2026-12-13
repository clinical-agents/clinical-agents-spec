# Runtime developer

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When an agent written for another runtime arrives, I want to know which behavior its author relies on so I can execute it consistently and explain where our environment cannot support it.

## Supporting jobs

1. Compare declared requirements with available tools, model capabilities, and local policy.
2. Preserve the scope of a proposed action while waiting for a reviewer and check whether conditions changed before resuming.
3. Demonstrate what happens after cancellation, a restart, or an ambiguous tool response.

## Current alternatives and concerns

I can provide a migration guide and special handling for each framework. Special handling helps early adopters but leaves later authors guessing about behavior.

Two implementations can read the same definition yet disagree about an expired approval or a retry. Silent differences are especially hard for clinic staff to diagnose.

## How CAS could help

- [Execution and workflows](../README.md#5-execution-and-workflows) could give implementers common expectations for pausing, resuming, and recovering interrupted work.
- [Clinical safety](../README.md#6-clinical-safety) could clarify which actions require a human decision and how to handle an unmet condition.

## Possible objectives

- Increase the proportion of shared workflow scenarios that yield equivalent observable outcomes across runtimes.
- Reduce per-agent compatibility exceptions and unexplained differences after recovery.

## Handoff

I agree on observable outcomes with the [tool provider](tool-provider.md) and take unresolved differences to the [CAS maintainer](spec-maintainer.md) with a reproducible example.

## Interview question

Tell me about the last agent that loaded successfully but behaved differently on your runtime. Where did the assumptions diverge?
