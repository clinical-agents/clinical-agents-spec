# AI model provider

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When customers ask whether they can switch to our next model, I want to show which tasks it handles under their constraints so they can decide whether an upgrade is worth testing.

## Supporting jobs

1. Identify required capabilities such as producing structured results and selecting an available tool.
2. Compare versions on representative tasks, tracking failures, latency, and cost under the same conditions.
3. Describe known limitations and changes that customers should evaluate in their own workflows.

## Current alternatives and concerns

We can publish general benchmarks or run a separate demonstration for each buyer. A tailored demonstration can be persuasive but difficult for another clinic to reproduce.

Valid structure can conceal poor content. A customer’s result may also depend on the agent instructions and data available at the site.

## How CAS could help

- [Agent definition](../README.md#1-agent-definition) could identify model requirements separately from agent and tool requirements, making incompatible uses easier to spot.
- [Evaluation and quality assurance](../README.md#8-evaluation-and-quality-assurance) could let us compare versions on shared cases and give clinics a basis for their own evaluation.

## Possible objectives

- Reduce engineering time spent repeating the same capability assessment for each customer.
- Reduce unexpected regressions reported by customers after a version change.

## Handoff

We share version details and limitations with the [agent developer](agent-developer.md). The site’s [evaluation lead](evaluation-lead.md) assesses the complete local workflow.

## Interview question

When a customer last postponed an upgrade, which result did they need that your benchmarks could not provide?
