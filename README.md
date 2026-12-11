# Where is my file?

Academic, non-official prototype illustrating a proposed residence-registration tracker for international type D visa students in Leuven.

## Run
Open index.html directly in a modern browser, or serve the directory with any static HTTP server. No external dependencies, accounts, server, credentials or data services.

## Demonstrate
- Start in applicant view for a synthetic case awaiting the next confirmed milestone.
- Switch to staff view, choose a case, and confirm the next milestone. The applicant view reflects the change and shows a simulated email notification.
- Report an incorrect status as an applicant; review it in staff view.
- Explore two exception cases: missing document and address-check follow-up. Staff must record the issue as reviewed before confirming the next milestone.
- Inspect all seven milestones by clicking through the horizontal process diagram; changing the selected demo case updates the actual statuses and exceptions. Inspecting a milestone never changes case data.
- Compare the existing routine-enquiry workflow with the proposed transparency layer in two horizontal lanes.
- See the disabled future document-upload area (no files can be selected, accepted or stored).
- Review the anticipated public value, pilot targets and illustrative staff-time scenario under About.
- Switch between English and Dutch.
- Reset at any time. State is in memory and resets on refresh.

This prototype contains synthetic case references only. It has no authentication, actual email delivery, legal decisions, records or municipal integration. Simulated dates do not predict processing times.

See [architecture](ARCHITECTURE.md) for the proposed production boundary.
