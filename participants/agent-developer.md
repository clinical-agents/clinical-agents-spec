# AI agent developer

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When a second clinic wants my patient summary agent, I want to reuse its behavior and tests across different EHRs and models so I can support both clinics with one release.

## Supporting jobs

1. Identify which inputs and tools the summary genuinely requires and what to do when a source is missing.
2. Find out whether the new site can supply those inputs with the required meaning and permissions.
3. Run the same reviewed cases at both sites and isolate any differences before shipping an update.

## Current alternatives and concerns

I could fork the agent for each site or target a single EHR marketplace. A fork may get a pilot running quickly, but every correction then has to reach both copies.

Matching data shapes can hide different meanings. A replacement model may produce valid output while omitting facts that reviewers consider important.

## How CAS could help

- [Agent definition](../README.md#1-agent-definition) could let me publish one versioned description of intended use, dependencies, outputs, and limits for both sites to inspect.
- [Evaluation and quality assurance](../README.md#8-evaluation-and-quality-assurance) could make a missing-note scenario reusable across local configurations and model versions.

## Possible objectives

- Reduce engineering days to bring the next clinic to an accepted trial.
- Increase the proportion of fixes delivered to every deployment from one release without regressions in reviewed cases.

## Handoff

I give the [integration engineer](integration-engineer.md) the context requirements and examples, and agree on expected results with the [evaluation lead](evaluation-lead.md).

## Interview question

Walk me through the last change you made solely for a second customer. What prevented reuse?
