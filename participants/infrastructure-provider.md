# Infrastructure provider

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When a clinic asks to move a workload into an isolated environment, I want to identify its dependencies and peak demand so I can offer a deployment the clinic can operate within budget.

## Supporting jobs

1. Inventory model access, data destinations, network dependencies, and storage needs.
2. Size capacity against bursts such as pre-visit preparation at the start of the day.
3. Exercise the workload with restricted connectivity and check what happens when capacity runs out.

## Current alternatives and concerns

We can size a dedicated environment from a pilot and overprovision it for busy periods. The extra capacity may cost less than repeated disruptions.

An undeclared external dependency can stop an isolated deployment. Detailed troubleshooting records can also undermine the clinic’s data-handling expectations.

## How CAS could help

- [Execution and workflows](../README.md#5-execution-and-workflows) could expose resource limits and long-running work that affect capacity planning.
- [Observability and audit](../README.md#7-observability-and-audit) could supply workload duration and cost measurements for comparisons across environments without requiring full clinical content.

## Possible objectives

- Reduce the difference between forecast and observed cost at comparable volume.
- Reduce peak-period delays while keeping the workload inside the agreed deployment boundary.

## Handoff

We agree on capacity and failure tests with [operations](operations-team.md) and document data destinations for the [privacy officer](privacy-officer.md).

## Interview question

What surprised you when a recent workload moved from a pilot to normal clinic hours?
