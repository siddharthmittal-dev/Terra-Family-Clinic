TERRA FAMILY CLINIC — PROFESSOR DEMONSTRATION
Local prototype walkthrough | approximately 6–8 minutes

Purpose
Show that one clinic workspace can connect appointment coordination, role-based
record access, source-grounded document explanations, and operational insights.
Describe it as a working academic prototype. The bundled records are generated
presentation data, not evidence of clinical or real-clinic model performance.

Before presenting
1. Start Docker Desktop, then start the local database, Redis, and API using the
   existing project setup. Start the frontend and open http://127.0.0.1:3000.
2. Check that the home page loads and the local API health check is available.
   Avoid changing environment files during the presentation.
3. Use only the Edge Guest window for the live demonstration. The three role
   buttons fill the local shared account credentials. Do not show passwords.
4. Keep one assigned patient PDF and the existing appointment data available.
   Do not upload or delete records, confirm a new booking, or edit outcomes live.

Walkthrough and talk track

1. Clinic workspace and roles — about 45 seconds
Show the home page and explain that the prototype brings records, scheduling,
and clinic operations into one local application. Point out the Patient,
Receptionist, and Owner entry points. Owner represents the doctor/administrator
for this prototype.

2. Patient record explanation — about 2 minutes
Sign in as Patient and open Assistant & records. Select an assigned prescription
or case document. Show its original PDF, then ask a plain-language question about
an instruction that appears in that document. Point out the answer's source/page
citation and AI-generated advice notice. Explain that the answer is grounded in
retrieved document text; unclear or important instructions should be checked with
the clinic. Show appointments or past visit information if useful.

3. Appointment workflow — about 1 minute
Open Appointments and show the available appointment information. In Assistant,
show that a proposed booking change is presented for review and requires an
explicit confirmation before it is saved. For a no-write presentation, stop at
the proposal; do not press Confirm or Cancel.

4. Receptionist access — about 1 minute
Sign out, sign in as Receptionist, and open the selected patient's records. Show
that only explicitly released current prescriptions/doctor notes are available.
Point out that archived medical history and patient upload controls are not
available to this role. Explain that the backend enforces these permissions.

5. Owner workspace and Insights — about 1½–2 minutes
Sign out, sign in as Owner, and open a patient record to show the broader clinic
view and appointment context. Open Insights. Distinguish current appointment
activity from saved historical CSV evaluation and the separate retention
estimate. Show a regression prediction and its comparison/evaluation details;
for individual no-show evaluation, point out ROC/AUC and calibration when shown.
Explain that these are exploratory results on the available generated history,
not validated operational forecasts.

6. Close with limitations and potential — about 45 seconds
Summarize the concept: a patient can understand a selected record with citations,
staff see information according to their role, and the owner can review clinic
activity and exploratory forecasts. State the current boundaries plainly:
local-only deployment, shared demonstration accounts, generated presentation
records, and more real-world validation/security work before production use.

Recovery if a live service or model is unavailable
- Show the workspace and existing data without retrying repeatedly.
- If an AI response cannot be generated, explain the intended indexed-PDF flow
  and use the original PDF/source view; do not present a fabricated answer.
- If saved historical evaluation appears instead of a current prediction, explain
  that the freshness guard withholds stale forecasts and preserves dated metrics.
- If role sign-in expires, return to the login screen and sign in again in Guest.

Suggested closing
“This prototype demonstrates the workflow and technical approach. Its generated
data and model results establish functionality and potential, not clinical
effectiveness. The next step toward real use would be individually owned records,
reviewed access workflows, and evaluation on appropriately governed real data.”
