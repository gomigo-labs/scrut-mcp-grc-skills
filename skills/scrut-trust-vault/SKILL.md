---
name: scrut-trust-vault
description: >-
  Run Scrut's Trust Vault (the public Trust Portal) through the Scrut MCP:
  publish and change portal content (compliance frameworks, controls,
  sub-processors, FAQs, updates, the About text) and its files, handle access
  requests, and manage who can see private documents. Use when the user wants
  to change what their Trust Portal shows or who has access to it. Not for
  Scrut's internal Vault file store (use scrut-vault-files). Triggers include
  "add our ISO 27001 certificate to the trust portal", "approve the access
  request from Acme", "decline that Trust Vault request", "give Jane Doe access
  to our pen test summary", and "remove the old FAQ from Trust Vault".
metadata:
  version: "1.0.0"
---

# Scrut: run the Trust Vault portal

Publish content to the Trust Portal, answer access requests and manage visitor
access, without leaving the conversation. Everything here is public-facing.

## What "Trust Vault" means here

- **Trust Vault is not the Vault.** Trust Vault is the public Trust Portal:
  every create, edit, upload and delete is live for visitors straight away (no
  draft step), and deletes can't be undone. The **Vault** (Compliance → Vault)
  is Scrut's internal file store (skill scrut-vault-files).
- **Content types** (`content_type`): `about` (one per entity; edit only),
  `compliances` (frameworks), `control_categories`, `controls`,
  `subprocessors`, `faqs`, `updates`. Controls and updates sit in a category.
  `isSystem: true` marks General, Compliance and Forms: updates can use them,
  controls can't, and they can't be renamed or deleted.
- **Private** — only compliances and controls have `is_private` (default
  `true`). It covers every file on the item: visitors need approved access.
- **Entities** — on a multi-entity portal, compliances, controls, FAQs and
  updates need `entity_ids` (Trust Vault entities, or Organization Wide alone);
  a sub-processor takes exactly one. Ignored on a single-entity portal.
- **Document IDs** — `documentId` is a file on an item (`remove_document_ids`,
  access `document_ids`, `scrut_get_document_content` with `document_type:
  "trust_vault_document"`). `vaultId` is its Vault record (`documents` /
  `add_documents` with `source: "vault"`). Never send one for the other.
- **Access requests and users** — a request is `pending`, `approved` or
  `declined`; an approved one is a Trust Vault user (`isExpired: true` once
  expired). `requestId` names both.
  `document_access` is `Full`, or `Partial` (only the private documents in
  `document_ids`). `nda_provider` is `No NDA`, `Clickwrap` (accepted on the
  first portal visit) or `Signed outside Scrut` (you upload the signed file).
  `expiry_duration` is `7_days`, `15_days`, `30_days`, `never`, or `custom` with
  `expiry_date` (`YYYY-MM-DD`, today or later), saved as end of day IST.

## Tools this skill uses

Pass `response_format: "json"` on every call; the field names below refer to
the JSON response.

- Read: `scrut_list_trust_vault_content` (one content type per call),
  `scrut_list_framework_library`, `scrut_list_trust_vault_access_requests`,
  `scrut_get_trust_vault_access_request_by_id`, `scrut_list_workspaces`,
  `scrut_list_entities`.
- **Write, acting at once** (no confirmation step of their own):
  `scrut_create_trust_vault_content`, `scrut_edit_trust_vault_content`,
  `scrut_upload_trust_vault_file` (signed upload of a document or logo),
  `scrut_approve_trust_vault_access_request`,
  `scrut_decline_trust_vault_access_request`, `scrut_add_trust_vault_user`,
  `scrut_update_trust_vault_user_access`.
- **Write, preview + `confirmation_token` first:**
  `scrut_delete_trust_vault_content`, `scrut_delete_trust_vault_user_access`.

## Procedure

Before **each** write, state the workspace, the exact items and text,
`is_private`, entities, recipients and expiry, say it is live straight away,
and wait for an explicit yes, unless the user named all of that themselves.

### A. Publish or change portal content

1. **Find the current state — never guess an ID.**
   `scrut_list_trust_vault_content` with `content_type`, plus `query`
   (substring of name, title, question, description…) or `entity_id`;
   `detail_level: "full"` adds descriptions and `documents[]`. Page with
   `offset = next_offset` while `has_more` (`limit` max 50). Zero or several
   matches → list names + IDs and ask. `frameworkLibraryId` comes from
   `scrut_list_framework_library`, `vendor_id` from `scrut_list_vendors`.
2. **Create** with `scrut_create_trust_vault_content`: arrays
   `control_categories`, `compliances`, `controls`, `subprocessors`, `faqs`,
   `updates` (1–50 rows in total, run in that order, so a control or update can
   use a `category_name` created in the same call).
   - Compliance: `framework_library_id` (or `framework_name`, custom),
     `implementation_level` (`Not Applicable` / `In Progress` /
     `Fully Implemented`); optional `auditor`, `description`, `is_private`,
     `entity_ids`, `documents` (≤15 `{ source, id, policy_id }`, source
     `vault` / `policy` / `procedure`; `policy_id` for a procedure only).
   - Control: `category_id` or `category_name`, `name`, `implementation_level`;
     optional `description`, `is_private`, `documents`, `entity_ids`.
   - Sub-processor: `vendor_id`, `display_name`, `website` (`http://` or
     `https://`), `location`, optional `description`; one per vendor.
   - FAQ: `question`, `answer`. Update: `title`, `category_id` or
     `category_name`, optional `description`. `notify_subscribers: true` (create
     or edit) emails the portal's verified subscribers: only when the user asks.
     It needs subscriptions on (else the row fails); with no portal domain the
     update is saved, no email goes out, and the row warns.
   Long text is Markdown, not HTML; `<script>`, `<iframe>`, event attributes
   and `javascript:` links are refused.
3. **Edit** with `scrut_edit_trust_vault_content`: arrays `about`
   (`entity_id`: omit on a single-entity portal; on a multi-entity one, the
   entity whose About to change — Organization Wide's can't change there),
   `control_categories` (`category_id`), `compliances` (`compliance_id`),
   `controls` (`control_id`), `subprocessors` (`subprocessor_id`), `faqs`
   (`faq_id`), `updates` (`update_id`). One row per item, only the fields to
   change; to change part of a description, send the whole field back.
   `entity_ids` replaces the list. `add_documents` attaches existing Scrut
   files; `remove_document_ids` detaches by `documentId` (the file stays).
4. **Upload a file or logo** with `scrut_upload_trust_vault_file` (needs a
   shell or HTTP client):
   - **Step 1:** `purpose` (`document` / `logo`), `target_type` (`compliance`
     / `control` for documents; `compliance` / `subprocessor` for logos),
     `target_id`, `filename`; optional `file_content_type`, `display_name`
     (documents) → `uploadUrl`, `headers`, `upload_token`.
   - **Step 2:** `curl -sS --fail -X PUT -H 'Content-Type: <headers…>'
     --upload-file '<path>' '<uploadUrl>'` (Content-Type exactly as returned).
   - **Step 3:** the same `purpose`, `target_type`, `target_id` plus
     `upload_token` → `status: "success"` with `document` or `logo`.
   Documents (up to 100 MB) follow the item's `is_private`; a logo (JPG/PNG,
   up to 200 KB) replaces the current one at once. The token works once, for
   1 hour. Never repeat `uploadUrl` or `upload_token` in replies or files.
5. **Delete** only when the user asked to delete these items; never to tidy up
   or as a workaround. Use `scrut_delete_trust_vault_content`: `compliance_ids`,
   `control_ids`, `control_category_ids`, `subprocessor_ids`, `faq_ids`,
   `update_ids` (1–50). The first call only previews (`willHappen`,
   `toDelete`, `toSkip`): say it can't be undone, wait for yes, repeat with the
   same IDs and `confirmation_token` within 10 minutes. `nothing_to_delete`
   has no token: say why (`toSkip`) and stop.
6. **Report** each row's status, `warnings` and `changes`. The call's
   `status` is `success`, `partial_success` or `none_succeeded`; never call a
   partial result a success.

### B. Answer access requests

1. `scrut_list_trust_vault_access_requests`: `status` (default `pending`;
   `approved`, `declined`, `all`), `query` (name, email, organization),
   `document_access`, `access_expired`, `requested_after` / `requested_before`
   (`YYYY-MM-DD`), `entity_id`. Then
   `scrut_get_trust_vault_access_request_by_id(request_id)` for
   `requestedDocuments`, `entities` and NDA details. Show the requester.
2. **Approve** (pending or declined only; ask the user for each choice):
   `scrut_approve_trust_vault_access_request` with `request_id`,
   `nda_provider`, `expiry_duration` (+ `expiry_date`), optional
   `document_access` (default: the request's own) and, for `Partial`,
   `document_ids` from `requestedDocuments` (omit to grant all of them). For
   `Signed outside Scrut`, first call with `nda_attachment_filename` (`.pdf`,
   `.doc`, `.docx`, ≤10 MB): it approves nothing and returns `uploadUrl`,
   `headers`, `nda_upload_token`. PUT the file, then repeat with the same
   choices and `nda_upload_token` instead of the filename. Approving emails the
   requester their access (when the portal has a domain): say so first.
3. **Decline** (pending only): `scrut_decline_trust_vault_access_request` with
   `reason` (1–500 characters) in the user's own words — ask; never write or
   infer one — and `notify_user` (default `false`; `true` emails the
   requester) only as the user says.

### C. Manage Trust Vault users

- **Add** (no request needed; emails an invitation):
  `scrut_add_trust_vault_user` with `first_name`, `last_name`, `email`,
  `organization_name`, `country`, `nda_provider`, `expiry_duration`,
  `document_access`; `document_ids` for `Partial` (private `documentId`s only);
  `entity_ids` (omit for Organization Wide). Refused if the email already has
  approved access. NDA upload as in B2.
- **Change**: `scrut_update_trust_vault_user_access` with `request_id` and only
  the fields to change. `document_ids` replaces the granted list and works only
  with Partial access (the user's, or `document_access: "Partial"` in the same
  call); `document_access: "Full"` drops it. Email and entities can't change.
- **Remove** (only when the user asked to remove this access; never to tidy up
  or as a workaround): `scrut_delete_trust_vault_user_access(request_id)` previews
  (`user`, `willHappen`, `confirmation_token`). Say access ends at once, the
  record is gone for good, and they must request again; wait for yes, repeat
  with the token. Expired users can't be removed; decline pending ones.

## Worked example

User: *"Put our ISO 27001 certificate on the trust portal, private."*

1. `scrut_list_framework_library(not_added_only: true)` → "ISO 27001"
   (`frameworkLibraryId: fl_…`). `scrut_list_entities` → one entity, so no
   `entity_ids`.
2. "I'll add **ISO 27001** to Acme's Trust Portal (Fully Implemented,
   private) with **iso27001-cert.pdf**. It goes live at once. Go ahead?" → yes.
3. `scrut_create_trust_vault_content(compliances: [{ framework_library_id:
   "fl_…", implementation_level: "Fully Implemented", is_private: true }])` →
   `results.compliances[0]`: `created`, `id: "cmp_…"`.
4. `scrut_upload_trust_vault_file(purpose: "document", target_type:
   "compliance", target_id: "cmp_…", filename: "iso27001-cert.pdf")` → PUT →
   same call with `upload_token` → `status: "success"`. Report it.

## Edge cases and honesty

- **Several workspaces.** On `tenant_required`, or with more than one, run
  `scrut_list_workspaces`, confirm, and pass `tenant_id` on every call.
- **Refusals pass through.** `module_not_in_plan`, or a role refusal for one
  content type (its rows fail, others go ahead): report it and stop.
- **Organization Wide grants.** On a multi-entity portal only a user who holds
  every entity may give a Trust Vault user Organization Wide access; otherwise
  Scrut refuses. Offer the user's own entities.
- **Unconfirmed or not sent.** A failed row that Scrut didn't confirm may be
  saved: check the list before resending. `not_sent` rows (`time_budget`) never
  ran: send only those again (deletes preview again).
- **Upload step 3 fails.** `attached: false`: retry step 3 once with the same
  `upload_token`. `attached: null`: check the list; if absent, restart.
- **Can't be done:** rename a library framework, move a control to another
  category, change a category's entities or a sub-processor's vendor. Renaming
  a Frameworks-module framework renames it there too: say so first.
- **Repeats.** A repeated FAQ question is still added, with a warning when the
  FAQs share an entity (or either is Organization Wide); updates can repeat:
  check first. An AI draft published with "start fresh" replaces live content.
- **Deleting** a sub-processor keeps the vendor; a compliance or control takes
  its files off the portal (they stay in Scrut). A category that still has
  controls, or a system category, is skipped. A category used only by updates
  is deleted: they keep its name and need a new category on their next edit.
- **Tool missing** on this connection: say so; don't look for another way.

## Changelog

- **1.0.0** — initial release: portal content, files, access requests, users.
