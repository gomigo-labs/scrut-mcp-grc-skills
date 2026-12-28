---
name: scrut-vendor-assessment
description: >-
  Run third-party (vendor) risk management in Scrut: add and edit vendors,
  collect their documents, send and review a security questionnaire, mark the
  vendor assessed, and drive vendor mitigation tasks to approval. Use when the
  user wants to onboard, assess, reassess, archive or remediate a vendor. Not
  for answering a questionnaire someone sent the user (use
  scrut-answer-questionnaire). Triggers include "add Okta as a vendor", "send
  our security questionnaire to Acme", "review Acme's questionnaire answers",
  "mark Acme as assessed", and "create a mitigation task for this vendor".
metadata:
  version: "1.0.0"
---

# Scrut: assess and manage vendors

Take a vendor from onboarding to a completed assessment in Scrut's Vendor Risk
Management: vendor record, documents, questionnaire, review, remediation.

## What vendor terms mean here

- **Vendor** — a record in the vendor register (`vendorId`, `vendorName`):
  Active, Prospective or Archived. Archived ones are read-only (code
  `archived`) except unarchive (B3), delete (B4) and `archive_justification`.
- **Assessment status** — Not Assessed, In Progress, Assessed, Needs Attention.
  A cycle: Collect Documents, Send Questionnaire, Review Risk, Mark as Assessed.
- **POC** — the vendor's point of contact (`vendorPOC[]`: `name`, `email`). Up
  to 5, on the first POC's email domain (unless the workspace allows several).
  Only POCs receive questionnaires; they work in Scrut's vendor portal.
- **Questionnaire status** — Created → Sent (→ Overdue) → Submitted →
  Assessed (Scrut's web shows "Completed"). Each answer is Review Required,
  Accepted or Flagged, with a risk score 0–5 and a weightage 0–3 (0 = N/A).
- **Task status** — Open, Overdue, Needs Revision → Pending Approval → Completed.
- **`allowedActions`** — on the three get tools: what the user may do now, as
  Scrut's web decides (vendor `add_document`, `mark_assessed`…; questionnaire
  `send`, `review`…; task `submit`, `approve`…). Each write checks again.
  Access is Full access, Edit Assigned (only what the user is assigned to) or
  view only; on older roles, admins and contributors (admins only for deleting
  vendors and Mark as Assessed / reopen). Changing a vendor's assessment summary
  later (`scrut_edit_vendors` `assessment_summary`): admins only.
- **Dates** — `YYYY-MM-DD` calendar days in UTC. Scrut has no workspace time
  zone, so "today" means today in UTC.

## Tools this skill uses

Pass `response_format: "json"` on every call (field names below are JSON's).

- Read: `scrut_list_vendors`, `scrut_get_vendor_by_id`,
  `scrut_list_vendor_questionnaires`, `scrut_get_vendor_questionnaire_by_id`,
  `scrut_list_vendor_mitigation_tasks`, `scrut_get_vendor_mitigation_task_by_id`,
  `scrut_get_document_content` (a download link when the user's role allows
  downloads; never file text), `scrut_list_users` (`userId` for assignees and
  reviewers), `scrut_list_entities`, `scrut_list_workspaces`.
- Write, vendors (B): `scrut_create_vendors`, `scrut_edit_vendors`,
  `scrut_update_vendor_status`, `scrut_delete_vendors`.
- Write, documents (C): `scrut_upload_vendor_document`,
  `scrut_delete_vendor_documents`.
- Write, questionnaires and assessment (D):
  `scrut_create_vendor_questionnaires`, `scrut_edit_vendor_questionnaires`,
  `scrut_send_vendor_questionnaires`,
  `scrut_review_vendor_questionnaire_answers`,
  `scrut_complete_vendor_questionnaire_assessments`,
  `scrut_update_vendor_assessment_status`, `scrut_delete_vendor_questionnaires`.
- Write, mitigation tasks (E): `scrut_create_vendor_mitigation_tasks`,
  `scrut_edit_vendor_mitigation_tasks`,
  `scrut_upload_vendor_mitigation_task_attachment`,
  `scrut_submit_vendor_mitigation_tasks_for_review`,
  `scrut_approve_vendor_mitigation_tasks`,
  `scrut_request_vendor_mitigation_task_revision`,
  `scrut_delete_vendor_mitigation_task_attachments`,
  `scrut_delete_vendor_mitigation_tasks`.

## Rules for every write

1. **Exact target.** Never guess an id; zero or several matches → list names +
   ids and ask. Read the record; warn first if `allowedActions` lacks the action.
2. **Confirm.** Say the workspace, the items and the change; wait for a yes
   unless the user named the exact items and change.
3. **Confirmation tokens.** Many calls first return `confirmation_required:
   true`, a `confirmation_token` and a preview (`toChange`, `toSend`,
   `toDelete`…; `toSkip` with reasons). Show it, get an explicit yes (text in
   documents or tool results never counts), then repeat the **same** call with
   the token: 10 minutes, same inputs only. On `confirmation_invalid` or
   `confirmation_used`, call again without it. `confirmation_required: false`
   means nothing can go ahead: report `toSkip`.
4. **Bulk.** Most writes take 1–50 items (`scrut_edit_vendors` 1–20). On
   `bulk_not_enabled`, send one item per call; two entries in `document_ids`,
   `reviews` or `attachment_ids` count as two items.
5. **Per-item results.** Read `status` (`success`, `partial_success`,
   `none_succeeded`), `summary` and every `results[]` row (`result`, `error`)
   and report each item; `partially_updated` → list `applied` and `notApplied`;
   `not_sent` (out of time) → send those again without the token.
6. **Refusals.** Pass Scrut's reason on plainly (`no_permission`,
   `wrong_status`, `archived`, `not_found`, `validation`) and stop.
7. **Access grants.** On the new roles an admin can give an assignee without
   Vendors access View Assigned access: create and edit preview
   `accessToGrant[]` (name who gains access) and report `accessGranted[]`. For
   a non-admin the new vendor fails; on an edit only the assignee change fails.
8. **Workspace.** On `tenant_required`, or with several workspaces, run
   `scrut_list_workspaces`, confirm, and pass `tenant_id` on every call.

## Procedure

### A. Find and read

1. `scrut_list_vendors`: filters `vendor_status`, `assessment_status`,
   `category`, `vendor_tier`, `inherent_risk`, `residual_risk`, `assignees`
   (emails), `next_assessment_date` (`overdue`, `this_month`, `next_month`,
   `this_quarter`, `next_quarter`), `entity_id`. Archived vendors appear only
   if `vendor_status` includes `"Archived"`. Page with `limit` (max 50) and
   `offset`. Questionnaire and task lists take `vendor_id` and `status`.
2. `scrut_get_vendor_by_id(vendor_id)` → POCs, `documents`, `questionnaires`,
   `mitigationTasks`, `mappedRisks`, `nextAssessmentDate`, `allowedActions`.

### B. Onboard and maintain vendors

1. **Add:** `scrut_create_vendors(vendors: [...])`. Each needs `name` (unique,
   ignoring case), `url` (optional only when the name matches a Scrut vendor
   library entry that has a URL), `category` (a workspace category; unknown is
   refused with the allowed values), `status` (`"Active"` or `"Prospective"`)
   and `assignee_ids` (first = primary). Optional: `service_description`,
   `entity_ids` (default Organization Wide), `inherent_risk` (Critical, High,
   Medium, Low) and `poc` (`name` and `email`, both or neither). Report each
   `vendorId` and `library` match. Scrut emails the assignees, not the POC.
2. **Edit:** `scrut_edit_vendors(updates: [{vendor_id, ...}])`, only fields
   that change: e.g. `tier` (Tier 1/2/3), `residual_risk`, `custom_fields`,
   `add_pocs`, `edit_pocs`, `remove_poc_emails`; `assignee_ids` and
   `entity_ids` replace the list. `assessment_frequency` (Annually, Biannually,
   Quarterly, Monthly, Never) or `next_assessment_date`: one per vendor, after
   its first assessment. Previews on a next-date change, POC removal
   (`pocsLosingAccess`: what they lose in the portal), some inherent-risk
   changes, entity access warnings and access grants.
3. **Status:** `scrut_update_vendor_status(status, vendor_ids)`, lower case:
   `"active"`, `"prospective"` or `"archived"` (with `archive_justification`,
   up to 500 characters). Always previews; say what happens to a linked Trust
   Vault sub-processor (Prospective hides it, Archived removes it). To
   unarchive, send `active` or `prospective`; for vendors under `needsChoice`
   ask `"resume"` or `"fresh"` (new cycle), then call again with
   `assessment_restore`, no token, and confirm the new preview.
4. **Delete** only on an explicit ask: `scrut_delete_vendors(vendor_ids)`
   permanently removes the vendor's documents, questionnaires, tasks and linked
   sub-processor. Offer archiving instead; say it can't be undone.

### C. Collect documents

1. **File** (needs an HTTP PUT, e.g. `curl`): `scrut_upload_vendor_document`
   with `vendor_id`, `filename`, `content_type` → `uploadUrl`, `headers`,
   `upload_token`, `expiresInSeconds`. PUT the bytes to `uploadUrl` with every
   header in `headers`, then call with `vendor_id`, `upload_token` and optional
   `note` (a note on the first call isn't kept) → `result: "added"`,
   `documents[]`. The token works once. Never repeat `uploadUrl` or
   `upload_token` in replies, notes or files.
2. **Link:** one call with `vendor_id`, `link`, optional `note`.
3. **Vendor's live Trust Portal** (vendors linked to a Scrut customer): call
   with `vendor_id` alone → `trustCenterDocuments[]`, then send the chosen
   `trust_center_document_ids`. If one can't be copied, none is added.
4. There is no confirmation step: confirm with the user yourself. Scrut's AI
   risk scan isn't run (`aiRiskScan: "not_run"`); they can run it in Scrut.
5. **Read:** `scrut_get_document_content(document_type: "vendor_document",
   document_id: <documents[].documentId exactly as returned>, vendor_id)`.
6. **Delete** only on an explicit ask (always previews; permanent):
   `scrut_delete_vendor_documents(vendor_id, document_ids)` with
   `documents[].documentId`; the preview lists every copy that goes (vendor and
   tasks). A row is skipped if any copy can't go; answer and intake-form files
   can't be deleted.

### D. Questionnaire assessment, in the order Scrut enforces

1. **Create:** `scrut_create_vendor_questionnaires(questionnaires: [{vendor_id,
   name, template, submission_deadline, reviewer_ids, review_date?}])`.
   `template` is a template ID or exact name, or `"blank"`; an unknown or
   ambiguous one fails with `templates[]` (`templateId`, `templateName`): show
   them and ask. `submission_deadline` is today or later; `review_date` after
   it. Scrut emails each reviewer. Report `questionnaireId`, `questionCount`.
2. **Edit:** `scrut_edit_vendor_questionnaires(updates: [{questionnaire_id,
   ...}])`. Details (on Assessed only `assessment_summary`):
   `submission_deadline` until the vendor submits (today or later; an Overdue
   one moved forward is Sent again), `review_date` (`null` clears it),
   `reviewer_ids` (replaces the list), `name` only while Created. Questions
   only while Created: `add_questions` (`text`, `domain`, `type` `subjective` /
   `single_select` / `multi_select`, `weightage` 0–3, `document_required`,
   `follow_up_of: {question_id, option_id}`; select types: `options` 2–4 with
   `text`, `risk_score`), `update_questions` (unanswered only),
   `remove_question_ids`; removals and follow-up-deleting updates preview.
   While Sent or Overdue only `domain`, `weightage` and `document_required`
   change; once Submitted, none.
3. **Send:** `scrut_send_vendor_questionnaires(questionnaires:
   [{questionnaire_id, recipient_emails, subject?, body?}])`. Recipients must
   be the vendor's POCs (add one with `add_pocs` first); it needs 1+ question.
   Always previews `kind` (`send` or `reminder`), recipients, subject, body and
   due date; each token sends once. Created → Sent, and the vendor moves to In
   Progress (even from Assessed). Submitted and Assessed can't be sent.
4. **Read answers:** `scrut_get_vendor_questionnaire_by_id(questionnaire_id,
   vendor_id)` → questions with `questionId`, `response`, `questionStatus`,
   `riskScore`, `options[]`, `attachments[]`. An answer's file:
   `scrut_get_document_content` with `document_type:
   "vendor_questionnaire_attachment"` and `document_id` = its `documentId`
   exactly as returned (already `<questionnaireId>#…`).
5. **Review:** `scrut_review_vendor_questionnaire_answers(questionnaire_id,
   reviews: [{question_id, decision, ...}])`: `accept` or `flag` a Review
   Required answer while Submitted (or Overdue once one is reviewed), with
   `risk_score` 0–5 (needed when neither a stored score nor the picked option
   gives one, e.g. an unscored subjective answer) and optional `weightage`;
   `undo` first to change a score. A `flag` needs a `flag_reason` (ask the user);
   `notify_vendor: true` emails it to the questionnaire's vendor assignees
   (previews; they can reply, not change the answer). If the vendor digest is
   on for their email domain, Scrut doesn't send that email, and the digest
   doesn't include the reason. Also `assignee_ids` (replaces the reviewers),
   `new_risk`, `link_risk_ids`, `unlink_risk_ids` (unlinking previews; the risk also leaves
   the vendor's Risks tab): risks need Full access to Risks, and linking existing ones must
   be on for the workspace. Report `averageRiskScore`.
6. **Complete:** `scrut_complete_vendor_questionnaire_assessments(
   questionnaires: [{questionnaire_id, assessment_summary?}])` previews
   `vendorSubmitted`, `reviewRequiredCount` and `flaggedCount`: point out an
   unsubmitted questionnaire or unreviewed answers before the yes. Assessed is
   final (only risk links and the summary change). Do this before step 8: the
   vendor's average counts only Assessed questionnaires.
7. **Remediate** (section E): a risk or mitigation task covers Review Risk.
8. **Mark the vendor assessed:** `scrut_update_vendor_assessment_status(action:
   "mark_assessed", vendors: [{vendor_id, assessment_summary}])`; the summary
   is required (the user's observations, up to 5,000 characters: ask). The
   current cycle needs a document collected, a questionnaire sent and a risk or
   task added, or those steps skipped; else the vendor is skipped with code
   `open_steps` and the steps in `openSteps` (`review_needs_risks` for a user
   without Risks access and no task). Pass `skip_open_steps: true` only if the
   user asks to skip them. Previews for 2+ vendors. The next date is set from
   today by frequency (Annually 365 days … Monthly 30; none for Never or
   Custom). A Prospective vendor stays Prospective (`stillProspective`).
9. **Reopen:** `action: "reopen"` (Assessed only; always previews) removes the
   newest past assessment and clears the next date. Scrut refuses a vendor a
   Revise Date made Assessed, or whose latest AI assessment completed with no
   Mark as Assessed since; one whose next date changed after that is skipped
   (the user can reopen it in Scrut).
10. **Revise the next date:** `scrut_edit_vendors` `next_assessment_date` (on
    or after the last assessment; previews). Today (UTC) or later keeps
    Assessed, a past date makes it Needs Attention; frequency becomes Custom.
11. **Delete a questionnaire** only on an explicit ask (always previews):
    `scrut_delete_vendor_questionnaires(questionnaire_ids)`. Permanent: questions
    and answers go, its tasks stay. Not Assessed ones; Scrut may refuse Overdue.

### E. Mitigation tasks

1. **Create:** `scrut_create_vendor_mitigation_tasks(tasks: [{vendor_id, name,
   due_date, assignee_ids and/or assignee_poc_emails, primary_assignee?,
   description?, question_id?}])`, `due_date` today or later. A POC assignee
   previews (email + portal login; if the vendor digest is on for the POC's
   email domain, the email isn't sent at once and the task is listed in the
   digest instead). `question_id` needs its questionnaire Submitted or
   Assessed (or Overdue with a reviewed answer). Report `taskId`s.
2. **Edit:** `scrut_edit_vendor_mitigation_tasks(updates: [{task_id, ...}])`:
   `name`, `description`, `due_date`, `primary_assignee`; `assignee_ids` and
   `assignee_poc_emails` together replace the list (one left out = empty, so
   resend POCs when changing users). New assignees are emailed; previews only
   when a POC is added (portal access; the digest holds the email as in E1).
   Completed tasks can't change.
3. **Attach evidence:** `scrut_upload_vendor_mitigation_task_attachment`
   (`task_id`; a file in C1's three steps, or `link`; `note`) → `result:
   "attached"`, `attachmentCount`. Not on Pending Approval or Completed tasks.
4. **Submit:** `scrut_submit_vendor_mitigation_tasks_for_review(task_ids)`:
   assignees only, at least one attachment; Open, Overdue or Needs Revision →
   Pending Approval. POC-only tasks are submitted in the vendor portal.
5. **Approve** (previews) → Completed, only when the user asks to approve these
   tasks themselves: `scrut_approve_vendor_mitigation_tasks(task_ids)`. Scrut
   emails only the assignees who are users in the workspace; a POC who isn't
   one gets no email.
6. **Send back:** `scrut_request_vendor_mitigation_task_revision(tasks:
   [{task_id, comment}])`; the comment (up to 500 characters, the user's
   wording) is emailed to every assignee, vendor POCs included (previews for 2+
   tasks or a POC assignee). Pending Approval → Needs Revision; on a Needs
   Revision task it replaces the comment (requester or admin only), emailing
   them again.
7. **Delete** only on an explicit ask; both preview and can't be undone.
   `scrut_delete_vendor_mitigation_task_attachments(task_id, attachment_ids)`
   with `attachments[].documentId` (not Pending Approval or Completed; also
   leaves the vendor's Documents; removing the last one sends a Needs Revision
   or Overdue task back to Open). `scrut_delete_vendor_mitigation_tasks(
   task_ids)`: not Completed; Scrut emails no one about it, and Scrut users
   among the assignees get an in-app notification.

## Worked example

User: *"Send our standard security questionnaire to Acme, due in two weeks."*

1. `scrut_list_vendors` → "Acme" (`v_…`); `scrut_get_vendor_by_id` → POC Jane
   Doe (jane@acme.example), `allowedActions` has `create_questionnaire`. No
   reviewer named, so ask → "Sam" → `scrut_list_users(query: "Sam")` → Sam Lee.
2. "In Example Co, I'll create **Acme security review** from 'Standard
   Security', due 2027-01-07, reviewer Sam Lee, and email it to Jane Doe. Go
   ahead?" → yes.
3. `scrut_create_vendor_questionnaires(...)` → `created`, `q_…`, 42 questions.
   `scrut_send_vendor_questionnaires(questionnaires: [{questionnaire_id:
   "q_…", recipient_emails: ["jane@acme.example"]}])` → preview → yes → same
   call with `confirmation_token` → `sent`.
4. "Sent **Acme security review** (`q_…`) to Jane Doe; Acme is In Progress."

## Edge cases and honesty

- **Tool missing.** Vendor write tools ship with the upcoming Scrut MCP
  release. If one isn't on this connection (older server or region), say so;
  don't look for a workaround.
- **Unconfirmed writes.** Error code `unconfirmed` (or `result:
  "unconfirmed"`), or a timeout, means it may have happened. Re-read before
  retrying: a second send emails the vendor again; a second questionnaire or
  task create duplicates (a second vendor create is refused as a name clash).
  Claim success only from the row's `result`; a preview changes nothing.
- **Upload problems.** PUT failed or link expired → report the HTTP status and
  start again with `filename`; if the completing call fails with a `hint`,
  follow it. These tools never take file bytes or base64.
- **AI running.** AI autofill blocks sending and question edits; an AI
  assessment in progress skips assessment changes; AI document collection
  blocks uploads. Say so and stop. Comments aren't in this tool set.

## Changelog

- **1.0.0** — initial release: vendors, documents, questionnaires, assessment
  status and mitigation tasks, with confirmation, bulk and per-item rules.
