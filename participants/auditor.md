# Compliance auditor

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When a patient questions how a message was sent, I want to reconstruct the decision from contemporaneous records so I can give a defensible account of what happened and what remains unknown.

## Supporting jobs

1. Identify the relevant execution, policy version, and people or services involved.
2. Compare the draft reviewed by a person with the message actually delivered and check the scope of approval.
3. Document evidence gaps and assign any follow-up finding to an owner.

## Current alternatives and concerns

I can correlate EHR history, application logs, and staff recollections. Clocks and identifiers may differ across systems.

An approval timestamp tells me little if the content was edited afterward. Collecting complete patient records for every review creates its own exposure.

## How CAS could help

- [Observability and audit](../README.md#7-observability-and-audit) could link tool results, human decisions, and versions in a reviewable sequence.
- [Lifecycle and governance](../README.md#9-lifecycle-and-governance) could help establish which deployment and local policies were active at the time.

## Possible objectives

- Reduce time to reconstruct a sampled action across systems.
- Increase the proportion of sampled actions traceable to the exact version reviewed using only necessary evidence.

## Handoff

I request scoped records from [operations](operations-team.md) and give the [privacy officer](privacy-officer.md) or [clinical safety lead](clinical-safety-lead.md) unresolved findings for follow-up.

## Interview question

Which fact was hardest to prove in your last review, and how did you handle the gap?
