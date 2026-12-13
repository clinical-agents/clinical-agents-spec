# Clinical tool provider

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When independent agents start using our scheduling service, I want them to interpret outcomes consistently so our team can support more clients without resolving the same booking disputes repeatedly.

## Supporting jobs

1. Describe what a request needs, what it changes, and which permissions it requires.
2. Distinguish a confirmed outcome from a rejection or an operation whose result is still unknown.
3. Give callers a way to reconcile an interrupted request and check older clients before changing behavior.

## Current alternatives and concerns

We can distribute a client library and publish examples for each partner. That gives us direct control when everyone uses the same language and library version.

An agent may treat a slot search as a reservation or repeat a request that already succeeded. A generic error message makes both problems harder to resolve.

## How CAS could help

- [Tools and interoperability](../README.md#3-tools-and-interoperability) could make inputs, results, and error meanings discoverable across different agent implementations.
- [Execution and workflows](../README.md#5-execution-and-workflows) could clarify when repeating a request is safe and which failures require reconciliation with the service.

## Possible objectives

- Reduce support cases caused by callers misinterpreting results.
- Reduce duplicate changes per interrupted request without leaving more requests unresolved.

## Handoff

We agree on retry behavior with the [runtime developer](runtime-developer.md) and give [operations](operations-team.md) a way to confirm what the service recorded.

## Interview question

Think of the last case where a caller and your service disagreed about success. What information was missing?
