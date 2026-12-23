---
name: scrut-upload-evidence
description: >-
  File an artifact into Scrut as evidence and move the evidence task on to its
  next step. Use when the user has produced or received a document (access
  review, config export, vendor report, screenshot, signed policy) or a link
  and wants it attached to the right evidence task in Scrut, needs a new
  evidence task for it, or wants to submit, approve or tidy up evidence.
  Triggers include "file this as evidence", "attach this to <evidence or
  control>", "upload this access review to Scrut", "create an evidence task
  for this report", and "submit this evidence for approval".
metadata:
  version: "3.0.0"
---

# Scrut: upload and attach evidence

Attach a file or a link to the correct evidence task in Scrut, then offer the
step that follows (submit for approval, or mark as uploaded).

## What "evidence" means here

- **Evidence task** — a record that collects proof for controls: `evidenceId`,
  `evidenceName`, `status` (Not Uploaded, Draft, Pending Approval, Needs
  Revision, Uploaded, Needs Attention), assignees and an approver.
- **Period** — set by the task's recurrence. The **current period** has the
  latest end date (`currentPeriod`). An attachment goes to the period its
  evidence date falls in.
- **Signed upload** — the Scrut MCP never receives file bytes. It returns an
  `uploadUrl`; your agent PUTs the file there, then calls the tool again with
  the `upload_token` so Scrut attaches it. An **evidence link** is an
  `https://` URL attached instead of a file.
- **Note** (≤ 500 characters) and **evidence date** (`YYYY-MM-DD` or epoch
  ms; default today; not in the future; inside one of the task's periods).
  Set a date only to file into an earlier period, and confirm it.
- **Approval workflow** — on: a Draft task is submitted, then its approver
  approves it to Uploaded. Off: a Draft task is marked as uploaded.
  `scrut_get_evidence_by_id` gives `approvalWorkflow` (on / off) and the next
  step (`nextStep.step`, `nextStep.tools`).
- **Confirmation token** — some calls return `confirmation_required: true`, a
  preview and a `confirmation_token` instead of acting. Show the preview, wait
  for an explicit yes, then repeat the same call with the token. It works
  once, for the same inputs only, for the time the tool's description states
  (10 minutes by default).

## Tools this skill uses

Pass `response_format: "json"` on every call; field paths below refer to it.

- `scrut_search_documents` — find tasks by name (`evidence[]`; pass
  `include_products: false`). `scrut_list_evidence` — browse when it misses.
- `scrut_list_controls` + `scrut_get_control_by_id` — control code → evidence.
- `scrut_get_evidence_by_id` — status, periods, approval workflow, next step.
- `scrut_list_users` — user IDs. `scrut_list_workspaces` — if several.
- **Write tools:** `scrut_upload_evidence` (filing), `scrut_create_evidence`
  (only when no task fits), `scrut_submit_evidence_for_approval` /
  `scrut_mark_evidence_as_uploaded` (next step), and the tools under "Other
  evidence actions".

## Procedure

1. **Find the target task — do not guess.**
   - **By name:** `scrut_search_documents` with a short `query` found
     word-for-word in the name (any case), e.g. `"access review"`; a plain
     substring match ("Q3 access review" won't find "User Access Reviews").
     Up to 10 per source (`limit` max 50). It includes Not Relevant tasks:
     check `isRelevant` on `scrut_get_evidence_by_id` and flag one. Still
     missing → page `scrut_list_evidence` (`limit` max 50; pass
     `offset = next_offset` while `has_more`); it hides Not Relevant tasks
     unless `relevance: "All"`.
   - **By control code:** page `scrut_list_controls` until `controlCode`
     matches (no code filter; pass `framework_ids` if known, and
     `control_scope: "Out of Scope"` for an out-of-scope control: the default
     is In Scope; same code in several frameworks → ask). Then
     `scrut_get_control_by_id` → `mappedArtifacts` with `artifactType`
     `"Evidence"`; flag any whose `isRelevant` is `"Not Relevant"`.
   - Pass the `id` (search), `evidenceId` (list) or `artifactId` (control) as
     `evidence_id`. Zero or several matches → list names + ids and **ask**.

2. **No task fits → offer `scrut_create_evidence`.** Only if the user agrees.
   Scrut needs a new `name` (unique, ignoring case), `assignee_ids` (at least
   one, from `scrut_list_users` with `query`), a `recurrence` (`annually`,
   `bi_annually`, `quarterly`, `monthly`, `never`) and `control_ids` (at least
   one, from `scrut_list_controls`). On newer evidence (`evidenceVersion:
   "newer"` on `scrut_list_evidence` rows) also a `description`, and an
   `approver_id` when the approval workflow is on (`approvalWorkflow` on any
   task's `scrut_get_evidence_by_id`). Ask for anything missing; never invent
   a value; leave optional fields out. Confirm, then call with
   `evidence: [{ … }]`. `confirmation_required` (access must change) → show
   the access changes; on a yes, repeat with the `confirmation_token`. Take
   the `evidenceId` from the `results[]` row with `result: "created"` (any
   other row says why not). Scrut emails the assignees.

3. **Read the task.** `scrut_get_evidence_by_id` → `status`, `currentPeriod`
   (`periodName`, `status`, `noActionNeededReason`) and `periods[]`.

4. **File or link?** A URL → link (step 7). A local file → step 6 (write
   chat-only content to a file first). That needs an HTTP PUT (`curl` or an
   HTTP tool); without one, offer the link path or the Scrut app. **Never**
   put file contents or base64 into a tool call.

5. **Confirm before writing.** Name the workspace (`scope.organizationName`),
   task (name + id), file or link, note, date and period, and the status
   change: adding to the **current** period moves Not Uploaded, Pending
   Approval, Uploaded or Needs Attention to Draft (an approval starts again);
   Draft and Needs Revision stay. An older period only moves Not Uploaded to
   Needs Attention. Wait for a yes unless the user named the exact task and
   file and the status won't go back to Draft; when an Uploaded or Pending
   Approval task would, always say so and ask. Then upload without pausing.

6. **File: prepare → PUT → complete.** One file at a time.
   - **Prepare:** `scrut_upload_evidence` with `evidence_id` and `filename`
     (with extension: Scrut sets the content type from it and refuses
     unsupported types, listing the supported ones). `content_type` and
     `display_name` are optional. Returns `attached: false`, `uploadUrl`,
     `headers`, `uploadToken`; both last 1 hour.
   - **PUT** to `uploadUrl` with every header in `headers` exactly as
     returned (`curl --upload-file` also sends the required
     `Content-Length`). Single-quote paths and URL (`'` → `'\''`):

     ```bash
     curl -sS --fail -X PUT \
       -H 'Content-Type: <headers.Content-Type>' \
       --upload-file '<local file path>' \
       '<uploadUrl>'
     ```

   - **Complete:** `scrut_upload_evidence` with the same `evidence_id`,
     `upload_token` (= `uploadToken`), optional `note` and `evidence_date`
     (ignored on prepare). Success: `result: "attached"`, `attachment`,
     `period`, `previousStatus`, `newStatus`.
   - If the period is marked **No Action Needed**, complete first returns
     `confirmation_required` with the reason attaching will replace. On a yes,
     repeat with the `confirmation_token` and the same `upload_token`.

   `uploadUrl` and `uploadToken` grant write access: use them only in the PUT
   and the complete call; never repeat them in replies, notes, files or
   commits.

7. **Link: one call.** `scrut_upload_evidence` with `evidence_id`,
   `evidence_link`, optional `note` / `evidence_date`; no `filename` or
   `upload_token`. The No Action Needed confirmation applies here too.

8. **Report, then offer the next step.** Say which task, what was attached,
   the period and `previousStatus` → `newStatus`. If `newStatus` is `null`,
   say the new status isn't known yet (pass on `note`). Re-read with
   `scrut_get_evidence_by_id` and act on `nextStep.step`:
   - `submit` → `scrut_submit_evidence_for_approval` (Pending Approval).
   - `mark_as_uploaded` → `scrut_mark_evidence_as_uploaded` (Uploaded).
   - `add_approver` → workflow on, no approver: ask who, set it with
     `scrut_edit_evidence` (`approver_id`), then submit.
   - `add_attachment_or_no_action_needed` → the current period is still empty
     (the file went to an older period); say so.
   - `approve_or_request_revision` / `none` → nothing for the uploader.

   Offer the step; run it only on a yes, with `evidence_ids: [<id>]` (one
   task needs no confirmation token).

## Other evidence actions

Only when the user asks for that exact action. Check `allowedActions` on
`scrut_get_evidence_by_id` first, and follow any confirmation step.

- `scrut_approve_evidence` — the approver approves Pending Approval tasks.
  Always previews; it acts in the user's name, so only on their own request.
- `scrut_request_evidence_revision` — the approver sends tasks back:
  `evidence: [{ evidence_id, comment }]` (comment ≤ 500 characters).
- `scrut_mark_evidence_no_action_needed` — `periods: [{ evidence_id,
  period_start, justification }]`; `period_start` is `current`, or
  `periodStart` / `periodStartIso` / the start day (`YYYY-MM-DD`) from
  `periods[]`. Only a period with no attachments can be marked. Previews if
  a Pending Approval or Uploaded task would go back to Draft.
- `scrut_archive_evidence_attachments` — `action` `archive` / `unarchive`,
  `attachments: [{ evidence_id, document_id }]`: `document_id` is
  `attachments[].documentId` unchanged; to unarchive, read
  `scrut_get_evidence_by_id` with `include_archived: true` and use
  `archivedAttachments[].documentId`. Kept and restorable; previews if a
  status would change or a No Action Needed reason would be removed.
- `scrut_delete_evidence_attachments` — same input (`attachments: [{ evidence_id,
  document_id }]`; `document_id` from `attachments[]`, or from
  `archivedAttachments[]` (read with `include_archived: true`) for an archived
  one); permanent; always previews: say it can't be undone.
- `scrut_edit_evidence` — `updates: [{ evidence_id, …only what changes }]`:
  name, description, `assignee_ids` (replaces the list), `approver_id`,
  `recurrence` (always previews; removes every No Action Needed reason),
  `next_review_date` (`YYYY-MM-DD`), `relevance` (`is_relevant`; a
  `justification` when false), `link_control_ids` / `unlink_control_ids`;
  tests: `link_test_ids` (older evidence only), `unlink_test_ids`,
  `ignore_tests` / `unignore_test_ids` (newer only).
- `scrut_edit_evidence_template` — read with `scrut_get_document_content`
  (`document_type: "evidence_template"`, `document_id` = the evidence ID),
  change only what was asked, send the whole `html` with its
  `content_version`. Saving doesn't attach: `scrut_upload_evidence` with
  `use_template: true` attaches it as a PDF.
- `scrut_upload_evidence` with `test_id` (from `mappedTests[]`) requests the
  linked test's export (`result: "export_requested"`; arrives in minutes).
- `scrut_delete_evidence` — deletes whole tasks, attachments and history;
  linked controls lose them. Always previews; can't be undone.

**Lists:** if a multi-item call is refused with reason `bulk_not_enabled`,
send one item per call. Multi-item answers carry `status` (`success`,
`partial_success`, `none_succeeded`), a `summary` and one `results[]` row per
item: report every row, never call a partial result a success, and resend
rows marked `not_sent`.

## Worked example

User: *"Attach this Q3 access review PDF to our user access reviews
evidence."*

1. `scrut_search_documents(query: "access review", include_products: false,
   response_format: "json")` → "User Access Reviews" (`id: ev_…`) in Acme.
2. `scrut_get_evidence_by_id` → Uploaded; current period "October 2026 -
   December 2026", Due On (empty).
3. "I'll attach **q3-2026-access-review.pdf** to **User Access Reviews**
   (`ev_…`) in Acme, note 'Q3 2026 user access review', dated today; it goes
   from Uploaded back to Draft until submitted again. Go ahead?" → yes.
4. Prepare → `curl` PUT → 200 → complete with `upload_token` and the
   note → `result: "attached"`, Uploaded → Draft.
5. `nextStep.step` is `submit`: "Submit it to the approver now?" → yes →
   `scrut_submit_evidence_for_approval(evidence_ids: ["ev_…"])` → Pending
   Approval; the approver was emailed.

## Edge cases and honesty

- **Ambiguous target** → ask with candidates; never attach to the wrong task.
- **Several workspaces.** On `tenant_required`, or more than one, run
  `scrut_list_workspaces`, confirm, and pass `tenant_id` on **every** call.
  `availableHere: false` = another region: tell the user to connect that
  region's Scrut MCP URL. An `upload_token` works only for its task and
  workspace.
- **PUT failed** → report the status: 411 no `Content-Length`; 413 over
  100 MB; 415 type not allowed, not a real file of that type, or a
  `Content-Type` other than `headers.Content-Type`. Fix it and PUT once more
  (prepare again after the hour). Fails again → stop.
- **`upload_failed` ("the file did not arrive")** → redo the PUT once, then
  complete; still failing → stop. **"File uploaded but not attached"** →
  retry complete **once** with the same `upload_token`; don't upload again.
- **`attached: null`** → Scrut didn't confirm. Check
  `scrut_get_evidence_by_id` before sending anything again; if the file isn't
  there, start a new upload (the token is used). Never resend a link
  unchecked: it would be attached twice.
- **Used, expired or mismatched token** → `upload_token`: start again from
  prepare. `confirmation_token`: call again without it for a fresh preview.
- **Scrut's refusals** (role, status rules, approval workflow on/off, module
  not in plan) → report the reason plainly and stop; no other way to write.
  Never claim success without `result: "attached"` or a success row.
- **Tool missing** (older server or region) → say so; no workaround.
- **One source per call** (file, link, template or test export). This skill
  files an artifact; it does not index its contents.

## Changelog

- **3.0.0** — offer `scrut_create_evidence` when no task fits; read the task
  first and warn when attaching sends it back to Draft; then offer the next
  step from `nextStep`. Add "Other evidence actions" with their confirmation
  steps, the `bulk_not_enabled` fallback and per-item results. Complete
  returns `result: "attached"` and `attachment` (was `attached: true` and
  `documentObject`); `evidence_date` takes `YYYY-MM-DD`; Scrut sets the
  content type from the extension; handle the No Action Needed confirmation,
  `attached: null` and PUT 411 / 413 / 415.
- **2.0.0** — move to `scrut_upload_evidence` (signed upload: prepare → HTTP
  PUT → complete, or a single link call). `scrut_upload_file` and
  `scrut_attach_evidence_document` were removed from the Scrut MCP. Find
  evidence with `scrut_search_documents`, or by control code via
  `scrut_get_control_by_id`. Confirm before writing; add workspace
  (`tenant_id`) handling and bounded retry rules.
- **1.0.0** — initial release: find evidence, upload a file or attach a link,
  with note and optional as-of date.
