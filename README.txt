V4.1: Publish complete firestore-rules-merge.txt before deploying. Existing single groups remain supported.
TWA e-KPI V2.9.1 — Firebase Cloud Edition
1. Firebase Console project ecrew-absensi-183ac: enable Authentication Email/Password and Cloud Firestore. Add hosting domain to Authentication authorized domains.
2. Merge firestore-rules-merge.txt into existing rules, do not replace other apps rules. Review overlapping wildcard allows; test in emulator before production.
3. Register admin via app (Pending). In Firebase Console Firestore ekpi_users/{UID}, set admin=true and status=Approved manually for trusted administrator. Login to initialize weights. No public admin bootstrap.
4. Deploy index.html, sw.js, manifests and icons via HTTPS. Do not publish private backup JSON. Restore old backup via Admin Backup menu; existing local accounts must register again.
5. All business data read from Firestore server; no local database. Signatures stored as compressed image data in Firestore (not Storage). Authentication session in memory. Dashboard refreshes every 30 seconds; other pages use loaded snapshot, logout/login to refresh. Internet required. Batch limit 500. Concurrent edits to same record can overwrite; review before production. No live Firebase or rules emulator test performed. User evaluation scores are client calculated; server-side score validation recommended before production.

Login password visibility toggle added.

V2.9.5: Admin may migrate legacy groups from Employee Register; existing reviews are unchanged. Assign new groups and user scopes manually. One KPI group per employee.

V2.9.5: Added Staff KPI group separately from Supporting Staff; existing records unchanged.

V3.1: Configure Job Description Management before evaluating. Templates stored in ekpi_settings/jobDescriptions. Historical snapshots preserved. Templates not included in existing JSON backup.

V3.3: automatic equal job description weight distribution on add/delete; exact cent-percent totals.

Reviewer Register requires additional admin-only Firestore rule in reviewer-rules.txt. Reviewer records are not included in legacy JSON backup.

V3.9: Admin-only individual evaluation deletion with confirmation. Existing Firestore rules unchanged.

V3.9: Click any employee row to open the existing employee detail/edit form.

V5.6: Editable job description weights, proportional redistribution with exact hundredth-percent totals.

V5.6: Employee details popup; Copy copies profile text to clipboard.

Profile photos: compressed JPEG stored in employee document.

V5.6: Purchasing job title and default Logistics / Purchasing mapping.

Department retains legacy division database key; new Division uses operationalDivision. Existing records remain unassigned until edited.

V5.6: Admin must review legacy Pilot employee mappings and user scopes. Existing history is unchanged. Legacy Pilot JD templates are fallback only until a new group template is saved.

V5.6: Separate job description, KPI target and measurement in evaluation breakdown.

V5.6: Review/approval authorized accounts can view all evaluation history.

V5.6: A4 portrait evaluation print preview for authorized users.

V5.7: Publish updated firestore-rules-merge.txt before use. Each evaluator and President Director uploads their own signature once; saved privately by UID. Existing evaluations are not retroactively signed.

V5.9: Duplicate editable draft and admin-only delete in evaluation details. Existing V5.7 rules unchanged.

V5.9: Publish rules, then Admin > Evaluator Register > Publish Registration Name List. Verify identity before approval. Republish after changes. Names and job titles are public; signatures are private.

V6.0: Publish updated rules. Admin can delete non-admin e-KPI profiles and personal signatures. Firebase Authentication accounts and historical evaluations remain.

V6.1: Returned evaluations can be revised and resubmitted by their original evaluator. Publish updated rules.

V6.2: Remove signature image borders in previews and reports. No rules changes.

V6.3: automatic signature only; horizontal clickable evaluation history. Rules unchanged.

V6.8: Justified PDF report paragraphs.

V6.8: Evaluation Details opens the native print dialog automatically after report images load. Manual print remains available.

V6.8: Employee photo in evaluation details; new reviews store photo snapshot.

V6.8: Shared admin/evaluator report layout and employee photo in print.

V6.8: live Employee Register search.

V6.9: Admin Employee Details includes individual A4 employee profile print / save PDF. No rules change.

V7.0: Publish updated firestore-rules-merge.txt before use. Approved President Director receives read-only Employee List; evaluation permissions unchanged.

V7.1: responsive evaluation details and advisory performance recommendations. Rules unchanged from V7.0.

V7.2: Parallel authorized reads after server profile validation; login progress and success toast. Rules unchanged.

V7.3: Engineering group and Engineering job title; Chief Engineering maps to Engineering for new mappings. Existing records and permissions require admin review. Rules unchanged.

V7.4: Firestore live review listener, in-app notification, no new rules. Open session only.

V7.5: KPI Breakdown horizontal scrolling and fixed readable column widths; print unchanged.

V7.6: Approval integrated into Evaluation History details; existing Approver permission retained.

V7.7: New Evaluation employee search and A-Z ordering; current selection retained during filtering.

V7.8: Deploy v7.8 Firestore rules, then Admin must Publish Registration Name List before registration.

V7.9: New Evaluation starts with no employee selected. Existing V7.8 registration rules remain required.

V8.0: unified prefix-search employee picker. Existing V7.8 rules unchanged.

V8.1: Integrated approval shows only the selected decision reason; confirmation required. No rules changes.

V8.2: Admin dashboard visual charts, approved score coverage and status counts. No rules change.

V8.3: President Director with review or approval access uses shared visual dashboard. Pending Approval opens filtered Evaluation History for authorized approvers. No rules changes.

V8.4: Explicit evaluation submit button, decimal scores, validation feedback, direct review write and failure feedback. No rules changes.

V8.5: Employee search matches any substring of name or ID, case insensitive. A-Z sorting retained.

V8.6: Sticky navigation for all roles; horizontal menu scrolling retained. No rules changes.

V9.1: department head defaults and expanded workflow roles. Admin must Save Workflow. Existing evaluations retain routes. Rules V9.0 unchanged.

V10.1: HRD added to Evaluator Job Title list; existing Human Resource Development retained.

V10.3: independent password visibility controls for both registration forms. No rules change.

V10.4: User Management tabs, employee approval, suspension, search and registration release. Testing release.

V10.6: report history spacing, compact typography and long date display (WIB). Rules unchanged.

V10.7: deploy rules first in staging; grant KPI groups and Can View Job Description / Can Edit KPI Weight; upload employee signature in Employee Register. Existing approval routes require scoped groups. Signatures snapshot only after acceptance. Weight overrides max 40 rows / 100 edits per template. Browser and Firebase emulator not tested.

V10.8: Configure Selected Job Titles for existing scoped evaluators before use. Old KPI group scopes do not grant access. Deploy new rules and app together. PD review exemption retained. Group-default weight edits require All Job Titles.

V10.9 – Fixed Wing / Rotary Wing Job Title separation
Six new job titles are available. Existing generic job titles remain on existing records and may still appear in permission choices if referenced by employee, account or template data. No automatic conversion of employee records, historical evaluations, job scopes or templates.
Admin: edit existing employee jobs and mapping; check role assignments; configure Job Title access and remove generic permissions if no longer needed. Create/import job-specific templates under each new title. Existing Flight Instructor / Company Check Pilot KPI groups are retained. Open Evaluation Workflow Management and verify/save the six new suggested routes before submission. Refresh public Employee Registration List if needed.
Security rules unchanged from V10.8; exact job title checks support the new strings. Browser and Firebase live testing not performed.

V10.10: Employee Evaluation Details uses the shared management report layout. Appeal selection is available per KPI only when pending employee review. No print controls for Employee. Rules unchanged.

V10.11: canonical template comparison; map key order ignored, real content/weight changes still rejected. Rules unchanged.

V10.12: Employee picker opens authorized employee list on click/focus, including empty search. Search by name or ID retained. Rules unchanged.

V10.13: fixed-width employee appeal column; side-by-side score and reason fields. Rules unchanged.

V10.14: screen-only appeal history cards; PDF and rules unchanged.

V10.15: Admin Evaluator Register Delete. Linked accounts and locked directory entries block deletion. Master and public registration entry removed atomically; reports retained. Rules unchanged.

V10.16: Admin master data settings, live listeners, add/edit/delete/deactivate. Publish included rules first. Back up before deployment. Reference checks are client-side; avoid concurrent master changes during administrative operations. Existing records and scopes are retained.
