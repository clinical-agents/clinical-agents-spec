# Healthcare integration engineer

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When a clinic selects an agent built against another EHR, I want to establish whether our data and tools meet its assumptions so I can deliver a working connection and explain any gaps before launch.

## Supporting jobs

1. Compare the agent’s requirements with local records, identifiers, and available operations.
2. Resolve differences in meaning, such as whether the latest note includes unsigned drafts.
3. Test representative cases with restricted access, missing records, and stale data. Document where the workflow needs to stop.

## Current alternatives and concerns

I can build a custom connector and maintain a spreadsheet of local mappings. This works well for a single project until another agent needs the same data.

A successful request with an empty result may mean no records, a filter mismatch, or restricted access. Those outcomes call for different handling.

## How CAS could help

- [Clinical context](../README.md#2-clinical-context) could make freshness, provenance, and missing-information expectations explicit for each source.
- [Tools and interoperability](../README.md#3-tools-and-interoperability) could let several agents reuse a tool integration and distinguish supported error outcomes.

## Possible objectives

- Reduce site-specific mappings duplicated across agents.
- Catch more mismatches in meaning before the first live use, measured against issues found after launch.

## Handoff

The [clinical informaticist](clinical-informaticist.md) confirms local meaning. I send reproducible gaps to the [EHR vendor](ehr-vendor.md) or [agent developer](agent-developer.md).

## Interview question

Tell me about a connection that passed technical tests but returned the wrong information. How did the team discover it?
