# CAS maintainer

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When two independent implementations handle the same workflow differently, I want to identify the smallest shared rule that resolves the disagreement so adopters can switch implementations without losing behavior they rely on.

## Supporting jobs

1. Reduce the disagreement to an example that both implementers can run and compare.
2. Check whether an existing standard already settles it and which choices belong to local policy.
3. Explain the expected outcome, add a conformance example, and assess what existing adopters would need to change.

## Current alternatives and concerns

We can clarify an issue in discussion or point to the reference runtime. That is quick, but future implementers may never find the conversation.

An overly detailed rule can exclude valid deployments. An ambiguous one can force every integrator to negotiate behavior separately.

## How CAS could help

- [Execution and workflows](../README.md#5-execution-and-workflows) provides a place to define observable workflow behavior, including the case where a reviewer cancels while a tool call is pending.
- [Lifecycle and governance](../README.md#9-lifecycle-and-governance) could make compatibility expectations explicit when a clarification changes previously accepted behavior.

## Possible objectives

- Reduce recurring interoperability disputes about the same behavior.
- Increase the number of independently reproduced examples accompanying proposed changes that affect compatibility.

## Handoff

I ask the [runtime developer](runtime-developer.md) and [EHR vendor](ehr-vendor.md) to check the example independently. The [evaluation lead](evaluation-lead.md) can identify questions that still need clinical review.

## Interview question

Which recent disagreement survived a careful reading of the spec, and what example finally clarified it?
