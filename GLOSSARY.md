# CAS glossary

This glossary defines the ubiquitous language of the Clinical Agent Specification (CAS). The examples follow a clinician preparing for a visit with the help of a patient summary agent.

## Agents and tasks

### Clinical agent

An AI system designed to perform tasks in a healthcare workflow. CAS uses **agent** as shorthand for clinical agent.

### Agent definition

A versioned description of an agent’s intended use, capabilities, limitations, and requirements for data, tools, permissions, and human oversight.

### Intended use

The purpose, users, and circumstances for which an agent is designed. The summary agent is intended to help clinicians review a patient’s history before a visit.

### Capability

A task or operation an agent can perform. An agent capable of writing a summary to a patient record may have permission only to read that record.

### Workflow

A sequence of related tasks carried out by people, agents, or other systems. In a pre-visit workflow, an agent drafts a summary and a clinician reviews it.

### Execution

One instance of an agent performing a task. Preparing a new summary for the same patient at a later visit is a separate execution.

## Clinical context and sources

### Clinical context

The information available to an agent for a particular task, including relevant patient records and details about the encounter, practitioner, and organization.

### Context requirement

A statement of what information an agent needs for a task. An agent may require a patient identifier even when no encounter has been selected.

### Data provenance

The history of a piece of information, including its origin and any changes made to it. A summary’s source links help a reviewer trace individual statements back to the records they came from.

## Tools and actions

### Tool

An operation available for an agent to invoke, such as retrieving a visit note from an electronic health record (EHR).

### Tool call

A single request by an agent to invoke a tool with specific inputs. An agent might call the same retrieval tool twice to fetch two different notes.

### Action

An operation an agent proposes or performs as part of a task. Saving a draft to the EHR and sending it to the patient are separate actions.

## Authorization and oversight

### Purpose of use

The reason for a particular request to access or use data. For example, a clinician requests a patient’s notes to prepare for that patient’s upcoming visit.

### Permission

Authority granted to an agent or user to perform a specific operation within a defined scope, such as reading one patient’s visit notes.

### Policy

A rule that governs when an agent may access data or take an action. A clinic’s policy might require clinician approval before a summary is saved to the EHR.

### Human oversight

The involvement of people in supervising an agent’s work, including reviewing its output, correcting it, or stopping an execution.

### Human approval

A person’s explicit agreement to a proposed action. A clinician can approve saving a draft to the EHR without approving its delivery to the patient.

## Audit and evaluation

### Audit event

A record of a significant occurrence, such as a clinician approving a draft, that identifies who did what and when.

### Evaluation scenario

A test case that pairs a clinical task and its starting context with an expected outcome. For example, if a visit note is unavailable, the summary should flag the gap and omit claims that depend on that note.
