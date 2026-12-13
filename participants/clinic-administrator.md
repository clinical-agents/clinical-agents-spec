# Clinic administrative staff

[All participants](README.md) · [Glossary](../GLOSSARY.md)

## Core job

> When a patient requests a different appointment while the phone queue is growing, I want to settle the change in one interaction so the patient and the clinic can rely on the same schedule.

## Supporting jobs

1. Confirm the patient, original booking, and acceptable alternatives.
2. Check which slot is still available and obtain the patient’s agreement.
3. Verify the final booking before sending a confirmation. If the response is unclear, check the schedule before trying again.

## Current alternatives and concerns

I can keep the booking screen open while talking to the patient and write a callback reminder when the schedule is unavailable.

Two people may select the same slot. A timeout after the booking changes makes it hard to know whether to retry.

## How CAS could help

- [Tools and interoperability](../README.md#3-tools-and-interoperability) could give the application distinct results for an unavailable slot, a confirmed change, and an unknown outcome.
- [Execution and workflows](../README.md#5-execution-and-workflows) could support safe retries where the booking service recognizes repeated requests and route uncertain changes to staff.

## Possible objectives

- Increase rescheduling requests resolved on first contact.
- Reduce duplicate bookings and confirmations that disagree with the schedule.

## Handoff

I pass unresolved booking discrepancies and the request reference to [clinical IT operations](operations-team.md). I retain responsibility for calling the patient back.

## Interview question

Think of the last booking that looked successful but needed a callback. How did you establish what happened?
