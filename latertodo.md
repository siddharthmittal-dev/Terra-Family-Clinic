# Work after the professor demonstration

The current goal is a working local prototype using the existing datasets.
These tasks are deferred; they are not requirements for the presentation.
No additional dataset generation or deployment is planned now.

## Patient identity and documents

- [ ] Map individual PDF case identities to individual appointment patients while retaining the shared presentation login if desired. Audit finding 2.
- [ ] Require confirmed patient/case ownership during upload and flag mismatches without trusting OCR alone. Finding 3.
- [ ] Add an owner-reviewed release/revoke workflow for current doctor notes and prescriptions visible to reception. Finding 4.
- [ ] Add richer document dates, types and status labels, plus duplicate-document management. Finding 11.

## Analytics and workflow

- [ ] Improve operational attendance/no-show reporting with resolved-outcome denominators and outcome coverage. Finding 6.
- [ ] Connect the owner assistant to the CSV evaluation evidence, preserving role restrictions and reporting dates. Finding 7.
- [ ] Make evaluation month labels and comparison conclusions fully data-driven for future dataset replacements. Finding 9.
- [ ] Reassess model training and retention evaluation only if additional data is supplied later; do not generate more data now.

## Future real-world preparation

- [ ] Consider individual accounts and patient ownership before any use with real patient data; shared role autofill remains an intentional local presentation choice.
- [ ] Copy an encrypted private backup to separately chosen storage when available.
- [ ] Expand OCR, conflicting-prescription and adversarial-document evaluations.
- [ ] Evaluate deployment only if the project scope changes; current use is local.

## Boundaries

Keep receptionist restrictions, source citations, AI notices and booking confirmation.
Do not inflate metrics or present generated-data results as established real-clinic performance.
Preserve original PDFs. Any targeted ownership correction should be recoverable.
