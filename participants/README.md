# Participants in CAS

A participant is someone whose work, decisions, or care could change when a clinical agent enters a workflow. One person may fill several roles. A small clinic might have the same person choose a supplier, manage the pilot, and review its cost.

Start with the decision you are investigating. For example, a clinic considering a patient summary agent can compare the [clinician’s review burden](clinician.md), the [manager’s investment decision](clinic-management.md), and the [developer’s work to support a second site](agent-developer.md).

## How to read the profiles

These are **working hypotheses** based on the [CAS scope](../README.md#scope) and [reference use cases](../README.md#reference-use-cases). The first-person statements are illustrative. Participant interviews and pilot measurements would help validate the proposed jobs and benefits.

The profiles use [Advanced Jobs to Be Done](https://zamesin.ru/producthowto/book/introduction-to-advanced-jobs-to-be-done/). Each follows one situation from a trigger through the result someone wants and why it matters. The supporting jobs and handoffs show how that result depends on other work. Alternatives and concerns explain why someone might keep their current approach.

Use the interview question to reconstruct a recent experience. Ask what the person tried, where work stopped, who else got involved, and how they judged the result. Check the proposed objectives against their actual criteria before choosing a target. Links under **How CAS could help** point to proposed areas of the specification.

## Care and clinic operations

| Participant | What they want to accomplish |
|---|---|
| [Patient](patient.md) | Understand and question a message or record about their care. |
| [Caregiver or patient representative](caregiver.md) | Coordinate a follow-up within the patient’s chosen boundaries. |
| [Clinician](clinician.md) | Decide which parts of a draft to use, correct, or reject. |
| [Care coordinator](care-coordinator.md) | Keep referrals moving across teams and organizations. |
| [Clinic administrative staff](clinic-administrator.md) | Resolve scheduling requests without duplicate bookings. |
| [Clinical coder](clinical-coder.md) | Verify proposed codes against signed documentation. |
| [Clinical researcher](clinical-researcher.md) | Identify candidates for further review under a study protocol. |

## Adoption and governance

| Participant | What they want to accomplish |
|---|---|
| [Clinic management](clinic-management.md) | Fund, expand, pause, or end an agent deployment. |
| [Procurement lead](procurement.md) | Compare suppliers and negotiate a workable exit. |
| [Clinical informaticist](clinical-informaticist.md) | Fit an agent into local workflows and information practices. |
| [Clinical safety lead](clinical-safety-lead.md) | Recommend limits on use and respond to safety concerns. |
| [Privacy officer](privacy-officer.md) | Assess which information a particular use requires. |
| [Security and identity lead](security-lead.md) | Control delegated access and revoke it when circumstances change. |
| [Compliance auditor](auditor.md) | Reconstruct whether an action followed the applicable policy. |

## Building and operating applications

| Participant | What they want to accomplish |
|---|---|
| [AI agent developer](agent-developer.md) | Deliver the same clinical capability across different sites. |
| [Clinical application developer](application-developer.md) | Present drafts and human decisions in a clinical application. |
| [Healthcare integration engineer](integration-engineer.md) | Connect local records and tools to an agent’s requirements. |
| [Evaluation and quality assurance lead](evaluation-lead.md) | Compare releases against a reproducible set of cases. |
| [Clinical IT operations team](operations-team.md) | Keep a deployment running and recover interrupted work. |

## Technology suppliers and project stewards

| Participant | What they want to accomplish |
|---|---|
| [EHR vendor](ehr-vendor.md) | Support multiple agents through a maintainable integration. |
| [Clinical tool provider](tool-provider.md) | Expose a reusable operation with clear outcomes. |
| [Clinical knowledge and terminology provider](knowledge-provider.md) | Preserve the meaning and version of supplied clinical content. |
| [AI model provider](model-provider.md) | Show where a model version fits and what changed. |
| [Infrastructure provider](infrastructure-provider.md) | Offer a hosting environment that meets deployment constraints. |
| [Runtime developer](runtime-developer.md) | Execute agent definitions consistently under local policy. |
| [Registry operator](registry-operator.md) | Help consumers discover and track compatible releases. |
| [CAS maintainer](spec-maintainer.md) | Resolve ambiguities between independent implementations. |

## Following a job across roles

A clinic wants to reduce preparation time for morning visits. A pilot produces summaries faster, but clinicians find that some recent notes are missing.

1. The [clinician](clinician.md) opens the chart to check every draft. The time spent verifying it changes the case for expansion.
2. The [clinical informaticist](clinical-informaticist.md) traces the omissions to a difference in when departments sign notes. The [integration engineer](integration-engineer.md) checks which notes the connection can retrieve.
3. The [agent developer](agent-developer.md) makes gaps visible. The [evaluation lead](evaluation-lead.md) tests the change on cases with missing notes and cases where no new note exists.
4. The [clinical safety lead](clinical-safety-lead.md) reviews the remaining risks. [Clinic management](clinic-management.md) compares total staff time and review findings with the original workflow before expanding.

## Who to interview by reference use case

These are starting points for interviews. Local workflows determine who makes each decision.

| [Reference use case](../README.md#reference-use-cases) | People to start with | Question to investigate |
|---|---|---|
| Clinical scribe | [Patient](patient.md), [clinician](clinician.md), [privacy officer](privacy-officer.md) | How do people resolve a disagreement about what was said during a visit? |
| Patient summary | [Clinician](clinician.md), [agent developer](agent-developer.md) | Which claims lead reviewers back to the chart? |
| Pre-visit preparation | [Clinical informaticist](clinical-informaticist.md), [integration engineer](integration-engineer.md) | What routinely arrives after preparation starts? |
| Clinical documentation review | [Clinician](clinician.md), [evaluation lead](evaluation-lead.md) | Which flags lead to corrections, and which cost time without improving the note? |
| Referral assistant | [Care coordinator](care-coordinator.md), [clinician](clinician.md) | Who follows up after a referral is sent? |
| Patient communication | [Patient](patient.md), [caregiver](caregiver.md), [application developer](application-developer.md) | How can a recipient tell who reviewed a reply and ask for clarification? |
| Clinical coding | [Clinical coder](clinical-coder.md), [knowledge provider](knowledge-provider.md) | What evidence is needed to verify a suggestion? |
| Care gap detection | [Clinical safety lead](clinical-safety-lead.md), [clinician](clinician.md), [knowledge provider](knowledge-provider.md) | How do reviewers distinguish a possible gap in care from a gap in the available records? |
| Administrative automation | [Clinic staff](clinic-administrator.md), [tool provider](tool-provider.md) | How do staff resolve a booking with an uncertain outcome? |
| Clinical research | [Clinical researcher](clinical-researcher.md), [privacy officer](privacy-officer.md) | When does screening end and a separate decision about outreach begin? |
