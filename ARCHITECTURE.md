# Concept architecture

The funded pilot preserves the existing procedure and uses staff-confirmed status updates. It does not require automated integration with university, police or federal records.

```mermaid
flowchart LR
 U[University] -->|Existing document handoff| C[Non-Belgians Office]
 P[Local police] -->|Existing address confirmation| C
 C -->|Staff verifies milestone| S[Status tracker]
 S -->|Only verified milestones| A[Applicant view]
 S -->|Existing notification channel| E[Email]
 A -->|Report incorrect status| C
```

## Proposed production boundary
- City office retains case ownership and responsibility for confirmation. The tracker is a limited publication layer.
- Applicant access: city-approved code-based mechanism; design and threat assessment before pilot.
- Staff access: individually authorised municipal role, least privilege; validate permitted transitions server-side.
- Store case reference, confirmed status, confirmation timestamp and minimal audit metadata in an approved environment.
- No underlying documents or names of individual officials in the applicant view.
- Staff can investigate reports of incorrect status; existing telephone/email/counter channels remain available.
- Use existing system/components where feasible. The proposed architecture is conditional on workflow and reuse assessment, not a claim about current municipal infrastructure.

## Prototype
A static HTML/CSS/JavaScript simulation with in-memory synthetic records. Student/staff view switching is illustrative, not access control. Transition validation is simulated, notifications are displayed locally only, and nothing is transmitted or persisted.

## Workflow assumptions
The seven displayed milestones are illustrative verified events based on the published registration sequence. Missing-document and address-check follow-up exceptions are also illustrative. A separate resolution event clears the exception without advancing the milestone. They are not a validated internal state model. Confirm labels, exceptions, owners, and timing with municipal staff before deployment.

## Impact boundaries
The before/after workflow represents a routine enquiry that might be avoided, not an observed outcome. The new manual status-recording task remains explicit. Evaluate net staff workload and repeat visits against a same-intake comparison group; the 50-hour example is gross time under stated assumptions, not a forecast or estimated return on investment.

## Published process mapping
The process diagram maps the illustrative tracker milestones to the [City of Leuven's published Type D student registration route](https://leuven.be/en/student-visa-leuven) and [KU Leuven's collection guidance](https://www.kuleuven.be/english/life-at-ku-leuven/immigration-residence/registration-at-town-or-city-hall/city-office-leuven-registrationperiod). The clickable milestone inspector is read-only and separate from the staff-confirmation simulation. The document submission placeholder is deliberately disabled; document ingestion is outside this pilot.
