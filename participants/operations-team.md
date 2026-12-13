# Clinical IT operations team

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When the morning queue stalls after an update, I want to establish what completed and restore service so staff can continue work without sending anything twice.

## Supporting jobs

1. Identify affected sites, versions, and executions and tell staff which workflow to use temporarily.
2. Determine which operations completed outside the agent and which are still waiting for a response.
3. Pause or roll back the affected release, reconcile uncertain work with staff, and verify recovery.

## Current alternatives and concerns

We can check individual vendor dashboards and reconcile the queue by phone. A manual fallback is useful when external systems disagree.

Rolling back software cannot undo a sent message. Troubleshooting can also expose more patient information than support staff need.

## How CAS could help

- [Observability and audit](../README.md#7-observability-and-audit) could link a failed execution to its tool results and deployment version while limiting what appears in support logs.
- [Lifecycle and governance](../README.md#9-lifecycle-and-governance) could make it easier to identify and suspend the affected release while other workflows continue.

## Possible objectives

- Shorten the time to restore a usable workflow, including the manual fallback.
- Reduce unresolved operations and duplicate actions after recovery.

## Handoff

I ask the [tool provider](tool-provider.md) to confirm uncertain outcomes and give [clinic staff](clinic-administrator.md) a list of items that need human reconciliation.

## Interview question

During the last interruption, how did you decide which items were safe to resume?
