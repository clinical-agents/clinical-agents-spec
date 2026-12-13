# EHR vendor

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When several clinics ask us to support different agents, I want to offer a stable way to access records and return drafts so we can serve those clinics without maintaining a custom product for each agent.

## Supporting jobs

1. Identify the record types, launch context, and operations the agents have in common.
2. Check how each operation fits existing user permissions and local options for reviewing drafts.
3. Verify that an EHR update preserves those behaviors and tell partners about incompatible changes.

## Current alternatives and concerns

We can maintain a curated marketplace with individual integrations. It gives us control over the experience, and partners already know our release process.

More integrations can increase support load. A common interface can hide whether a local installation supports a particular write or review step.

## How CAS could help

- [Tools and interoperability](../README.md#3-tools-and-interoperability) could let us describe supported operations and return useful errors when a site lacks a requested feature.
- [Identity and authorization](../README.md#4-identity-and-authorization) could make the agent, user, and patient involved in each request visible to our existing access controls.

## Possible objectives

- Reduce custom integration work and support tickets per additional agent.
- Reduce partner workflows broken by an EHR upgrade, including those using local configuration options.

## Handoff

We give the [integration engineer](integration-engineer.md) supported operations and example results. The [application developer](application-developer.md) needs to know which review steps the EHR already provides.

## Interview question

Compare the last two agents you integrated. Which pieces did you rebuild, and why?
