# Clinical safety lead

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When a new release changes how an agent handles missing records, I want to identify where people could act on incomplete information so I can justify a narrower rollout or recommend a pause.

## Supporting jobs

1. Identify consequential errors and the point in the workflow where someone could catch each one.
2. Exercise those cases with representative users, including a missing source and an unavailable reviewer.
3. Specify acceptable uses, unresolved risks, escalation contacts, and conditions for resuming after a pause.

## Current alternatives and concerns

I can convene a review panel and examine screenshots and incident reports. Old screenshots become weak evidence once a model or workflow changes.

An average score can conceal a rare failure. Requiring approval for every step may encourage reviewers to click through.

## How CAS could help

- [Clinical safety](../README.md#6-clinical-safety) could express which actions need review and when the agent should abstain or escalate.
- [Evaluation and quality assurance](../README.md#8-evaluation-and-quality-assurance) could turn a reported omission into a scenario that reviewers can revisit for each release.

## Possible objectives

- Increase the share of identified high-impact failures covered by reviewed scenarios.
- Shorten the time from a credible report to a decision about continued use.

## Handoff

I provide [clinic management](clinic-management.md) with a recommendation and its limits. [Operations](operations-team.md) needs a precise description of the affected deployments.

## Interview question

Recall a release you restricted. What evidence would have convinced you to widen its use?
