# Registry operator

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When a publisher replaces a widely used agent version, I want consumers to identify what changed and which release they depend on so they can plan an update without losing access to their deployment history.

## Supporting jobs

1. Distinguish the publisher, agent, and version from similarly named entries.
2. Expose requirements, limitations, and compatibility changes before a consumer selects a release.
3. Communicate withdrawal or replacement while keeping enough version history for investigation.

## Current alternatives and concerns

We can curate a catalog manually and send release announcements to a mailing list. This gives us flexibility when publishers provide uneven information.

A listing may be mistaken for clinical endorsement. Clinics that mirror a catalog locally may miss a withdrawal notice.

## How CAS could help

- [Agent definition](../README.md#1-agent-definition) could supply comparable information about intended use and dependencies for each listing.
- [Lifecycle and governance](../README.md#9-lifecycle-and-governance) could help publishers and consumers distinguish an available update from a version approved for use at a particular site.

## Possible objectives

- Reduce listings whose required dependencies are discovered only during installation.
- Shorten the delay between a publisher’s withdrawal and its visibility in downstream catalogs.

## Handoff

The [agent developer](agent-developer.md) supplies release information. [Clinic operations](operations-team.md) checks which local deployments are affected and coordinates any change.

## Interview question

Describe the last release you withdrew or replaced. How did consumers learn whether they were affected?
