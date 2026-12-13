# Security and identity lead

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When an agent needs to work on a clinician’s behalf across several clinics, I want to limit its authority to the active task so I can account for access and withdraw it reliably.

## Supporting jobs

1. Identify the initiating user, agent, organization, patient, and requested operation.
2. Agree on the narrowest permissions that support the workflow and verify expected denials alongside permitted cases.
3. Check how a role change or withdrawal affects pending work and investigate exceptions.

## Current alternatives and concerns

I can provision a separate service account for each integration and reconcile it against staff access lists. That makes attribution difficult for shared background work.

A workflow can continue after the initiating user changes roles. A broad service account may obscure whose authority applied at the time.

## How CAS could help

- [Identity and authorization](../README.md#4-identity-and-authorization) could distinguish agent identity from delegated user authority and express patient and tool boundaries.
- [Observability and audit](../README.md#7-observability-and-audit) could help reviewers connect an access decision to the execution that requested it.

## Possible objectives

- Reduce grants that exceed the documented needs of a task.
- Shorten the interval between access withdrawal and enforcement across active deployments.

## Handoff

The [privacy officer](privacy-officer.md) clarifies permitted uses. I give the [integration engineer](integration-engineer.md) both allowed and denied examples to verify locally.

## Interview question

Describe a recent access change involving a background process. How did you establish that the change took effect?
