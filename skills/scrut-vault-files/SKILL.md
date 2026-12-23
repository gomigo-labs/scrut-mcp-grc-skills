---
name: scrut-vault-files
description: >-
  Organise Scrut's internal Vault (Compliance → Vault) through the Scrut MCP:
  find files and folders by name or by the text inside files, download them,
  create folders, upload files, rename, move, tag, and set entities or AI
  readability, manage Vault tags, and delete items. Use when the user wants to
  find, file or tidy documents in Scrut's own file store. Not for the public
  Trust Portal (use scrut-trust-vault). Triggers include "upload these policies
  to the Vault", "find our pen test report in the Vault", "move the 2025 audit
  folder under Archive", "tag these files for security questionnaires", and
  "delete the old drafts folder from the Vault".
metadata:
  version: "1.0.0"
---

# Scrut: organise the Vault

Find, add, rearrange and remove files and folders in Scrut's Vault, so the
user's documents are filed where their team and Scrut's AI features expect them.

## What "the Vault" means here

- **The Vault is not Trust Vault.** The Vault (Compliance → Vault) is Scrut's
  internal file store; nothing here is published. Trust Vault is the public
  Trust Portal (skill scrut-trust-vault). A Vault file attached to a Trust Vault
  compliance or control has its own copy on the portal.
- **Vault ID** — every file and folder's `id`. Use it to open a folder, read a
  file, in every write tool, and as the `vaultId` when attaching a Vault file to
  Trust Vault. The top level is `"root"` (for a parent, folder or move target).
- **Names** — trimmed, 1–100 characters, and unique in their folder among files
  and folders, case-sensitive ("Policies" and "policies" can both exist).
- **Entities** — which entities a file is available to; Organization Wide can't
  be combined with others. A folder's entities come from its files.
- **Tags** — at most 10 per workspace; they label items so each questionnaire's
  autofill uses only matching Vault content. Folders and TXT, MD, DOC, DOCX,
  PDF, HTML, CSV and XLSX files can be tagged; other files can't.
- **AI readable** — whether Scrut Teammates can read the item: `true` / `false`
  for a file, `fully` / `partially` / `no` for a folder. Only the file types
  above can be AI readable, and Scrut makes a tagged file AI readable.
- **Gated fields** — entities are left out on single-entity workspaces, AI
  readability on workspaces without Scrut's AI features, tags when tags are
  switched off. An input for a hidden field (`entity_id(s)`, `ai_readable`,
  `tag_ids`) is refused, not ignored.

## Tools this skill uses

Pass `response_format: "json"` on every call; the field names below refer to
the JSON response.

- Read: `scrut_search_documents` (read `vaultItems[]`),
  `scrut_list_vault_items`, `scrut_get_document_content`
  (`document_type: "vault_file"`), `scrut_list_vault_tags`,
  `scrut_list_workspaces`, `scrut_list_entities`.
- **Write, acting at once:** `scrut_create_vault_folders`,
  `scrut_upload_vault_files` (signed upload), `scrut_edit_vault_items` (asks for
  a `confirmation_token` only to turn AI readability off on an item with its own
  tags), `scrut_manage_vault_tags` (asks for one whenever `delete` is sent).
- **Write, preview + `confirmation_token` always:** `scrut_delete_vault_items`.

## Procedure

Before each write, state the workspace, the items (name, path, Vault ID) and the
change, and wait for an explicit yes unless the user named the exact items and
change themselves.

1. **Find the item — never guess an ID.**
   - **By name or text, anywhere:** `scrut_search_documents(query)` →
     `vaultItems[]`: `id`, `name`, `kind` (`file` / `folder`), `path`,
     `file_type`, `matched_on` (`name` / `content`) and, for a text match, a
     `snippet`. It matches whole words, parts of words (3+ letters) and close
     spellings, best first; `limit` is per source (default 10, max 50);
     `entity_id` narrows `vaultItems` only. Images, audio, video, zip, very
     large or password-protected files, and files whose text Scrut hasn't read
     yet, match by name only. Changes take about a minute to show: if a recent
     item is missing, browse before saying it isn't there.
   - If `source_errors` has an entry with `source: "vault"` (`not_available`,
     `access_check_failed`, `search_failed`), say the Vault couldn't be
     searched, not that nothing matched, and browse instead.
   - **Browse:** `scrut_list_vault_items(folder_id)` (leave it out for the top
     level) → `folder` (`id`, `name`, `path`), `summary`, and `items[]`: `id`,
     `name`, `type`, `parentFolderId`, `entities`, `tags`, `aiReadable`,
     `fileType`, `extension`, `addedBy`, `addedOn`, `modifiedOn`. Filters
     `item_type`, `tag_ids`, `entity_id`, `ai_readable`, `added_by` (email),
     `file_extension` combine with AND (`file_extension` matches files only).
     Page with `offset = next_offset` while `has_more` (`limit` max 50); no
     name search.
   - Zero or several matches → list name, path and ID, and ask.
2. **Read or download** with `scrut_get_document_content(document_type:
   "vault_file", document_id: <Vault ID>)`.
   - **File:** `path`, `entities`, `tags`, `aiReadable`, `addedBy`, `addedOn`,
     and `templateUrl`, a signed download link (`downloadExpiresInSeconds`),
     when the user may download it; otherwise `note` says why. File text is
     never extracted (`text` is `""`): to read the contents, download the file.
   - **Folder:** downloads it as a zip, and Scrut also emails the user a link
     that works for 7 days. `status: "ready"` → `templateUrl` (1 hour).
     `"preparing"` → call again with only `download_request_id` (and
     `tenant_id`) until `checkUntil` (5 minutes after the start); each check
     waits about 25 seconds. `"check_email"` → stop checking: the link comes by
     email; if nothing arrives, they can ask for the folder again. An empty
     folder gets a `note` and no download.
3. **Create folders** with `scrut_create_vault_folders(folders: [{ name,
   parent_folder_id, tag_ids }])`, 1–50 per call, each under its own parent
   (leave `parent_folder_id` out for the top level). For nested folders, create
   the parent first, then call again with its new `id`. Rows: `name`, `id`,
   `parentFolderId`, `path`, `result` (`created` / `failed`), `tags`, `error`.
4. **Upload files** with `scrut_upload_vault_files` (needs a shell or HTTP
   client; never put file bytes in a tool call):
   - **Step 1:** `files` (1–10), each `{ filename, content_type }`, plus
     `folder_id`, `entity_ids`, `tag_ids`, `ai_readable` for the whole call; a
     file can carry its own of these four.
     Returns `upload_token` (only when a file passed), `expiresAt`, and per file
     `{ filename, uploadUrl, headers }` or `{ filename, error }`.
   - **Step 2:** PUT each passing file to its own `uploadUrl`:
     `curl -sS --fail -X PUT -H 'Content-Type: <headers.Content-Type>'
     --upload-file '<path>' '<uploadUrl>'`.
   - **Step 3:** call with `upload_token` alone. Sending `files`, `folder_id`,
     `entity_ids`, `tag_ids` or `ai_readable` with it is refused: the token
     carries them. Rows: `filename`, `id`, `folderId`, `path`, `result`
     (`added` / `failed`), `entities`, `tags`, `aiReadable`, `note`, `error`.
   - Files up to 100 MB, of the types Scrut's web upload accepts. With no
     `entity_ids` a file is Organization Wide. If any file in the call can't be
     tagged, tags refuse the whole call: split it. Tags with `ai_readable:
     false` are refused on upload: upload, then turn it off with step 5.
   - Links and token last 1 hour; finishing twice fails each file as a
     duplicate. Never repeat `uploadUrl` or `upload_token` in replies or files.
5. **Change items** with `scrut_edit_vault_items(updates: [{ item_id, … }])`,
   1–50 per call, one update per item (an item listed twice refuses the call).
   Send only what changes; there is no description field.
   - `name`; `move_to_folder_id` (a folder's Vault ID or `"root"`; moves
     everything inside; never into itself or its sub-folders); `entity_ids`
     (files only; the exact final list, at least one); `tag_ids` (replaces the
     tags; `[]` removes all) or `add_tag_ids` / `remove_tag_ids` (not with
     `tag_ids`); `ai_readable`. They run in that order.
   - When a file's tags change and it still has tags, Scrut turns its AI
     readability on unless the same update sends `ai_readable: false`.
   - `confirmation_required` (AI readability off on an item with its own tags):
     show `toChange` (items, their tags, `questionnairesAffected`), say those
     questionnaires stop using the items for autofill, wait for yes, then repeat
     the same call with `confirmation_token`.
   - Rows: `itemId`, `name`, `type`, `result` (`updated` / `unchanged` /
     `partially_updated` / `failed`), `changes` (`field → { from, to }`),
     `applied` / `notApplied`, `warnings`, `error`.
6. **Manage tags.** `scrut_list_vault_tags` → `tags[]` (`id`, `name`,
   `filesTagged`, `foldersTagged`, `questionnairesTagged`), `tagsLeft`,
   `renameDeleteBlocked`. `scrut_manage_vault_tags` takes `create: [{ name }]`,
   `rename: [{ tag_id, name }]`, `delete: [tag_id]` (1–10 each) and runs
   deletes, then renames, then creates. After the call the tags must fit: at
   most 10; names unique ignoring case; 1–15 letters, numbers, spaces, hyphens
   or underscores. Otherwise nothing changes and every problem is listed
   (`tag_rules`). With `delete` (only tags the user asked to delete), the first
   call returns `toDelete` (with usage
   counts), `toRename`, `toCreate` and a `confirmation_token`: say the tags
   leave every file, folder and questionnaire, and questionnaires left with no
   tags use the whole Vault again; wait for yes, then repeat with the token.
   Rows: `tagId`, `name`, `action`, `result` (`created` / `renamed` /
   `unchanged` / `deleted` / `failed`), plus the `tags` now. To tag items, use
   step 5.
7. **Delete** only when the user asked to delete these items; never to tidy up
   or as a workaround. Use `scrut_delete_vault_items(item_ids)`, 1–50 per call. The
   first call deletes nothing: `toDelete` (`itemId`, `name`, `type`, `path`,
   `contains` — the sub-folders and files the user can see — and
   `usedInTrustVault`), `toSkip` (`itemId`, `code`, `reason`, `message`),
   `notes`, and a `confirmation_token` (none when every item is skipped). Say
   it is permanent and can't be undone, that a folder takes everything inside
   it in every entity, and that a file used in Trust Vault keeps working on the
   portal but can't be attached again from the Vault. Wait for yes, then repeat
   with the same `item_ids` and the token (it works for 10 minutes). Only the
   listed items are deleted. Rows: `deleted` / `skipped` / `failed`.
8. **Report** each item's result and reason, and the `summary` (`requested`,
   `succeeded`, `failed`, plus `skipped`, `not_sent` or `unconfirmed` when
   present). The call's `status` is `success`, `partial_success` or
   `none_succeeded`; never report a partial result as a success.

## Worked example

User: *"Upload these two SOC 2 reports to our Audits folder and tag them
Security."*

1. `scrut_search_documents(query: "Audits", response_format: "json")` →
   `vaultItems[]`: one folder, "Audits" (`kind: "folder"`, `id: 7f3c…`).
   `scrut_list_vault_tags` → "Security" (`id: 2b9e…`). Both files are PDFs, so
   they can be tagged.
2. "I'll upload **soc2-type2-2026.pdf** and **soc2-bridge-letter.pdf** to
   **Audits** in Acme, tagged **Security** (that makes them readable by Scrut
   Teammates), available Organization Wide. Go ahead?" → yes.
3. `scrut_upload_vault_files(files: [{ filename: "soc2-type2-2026.pdf",
   content_type: "application/pdf" }, { filename: "soc2-bridge-letter.pdf",
   content_type: "application/pdf" }], folder_id: "7f3c…", tag_ids:
   ["2b9e…"])` → two `uploadUrl`s and an `upload_token`. PUT each file.
4. `scrut_upload_vault_files(upload_token: "<upload_token>")` → both rows
   `added`. Report: "Added both files to Audits, tagged Security, AI readable,
   Organization Wide."

## Edge cases and honesty

- **Several workspaces.** On `tenant_required`, or when the user has more than
  one, run `scrut_list_workspaces`, confirm, and pass `tenant_id` on every
  call, upload steps and zip checks included.
- **Refusals pass through.** No Vault in the plan (`module_not_in_plan`), no
  Vault access, or a role that can't make the change: report Scrut's reason and
  stop. A missing folder and one the user can't open get the same "not found"
  message; don't guess which.
- **Users limited to some entities** can't delete a folder that holds files,
  change a folder's AI readability, or download a folder as a whole, because
  Scrut would touch files in entities they can't see. Offer to act on the files
  they can see, or to ask an admin. On upload they pass their own `entity_ids`.
- **Unconfirmed.** A row with error code `unconfirmed` may have happened. Check
  the item in Scrut (list or search again) before trying again; never call it
  done or failed. `partially_updated` names what was and wasn't applied.
- **Not sent.** Rows with `result: "not_sent"` were never sent (the call ran out
  of time): send only those again in a new call; for deletes that new call
  previews them first.
- **Tag rename and delete** are refused while any questionnaire autofill runs
  (`autofill_running`; `renameDeleteBlocked: true`); creates still work. Try the
  rest later. Tag usage counts update in the background and can lag.
- **Tool missing** on this connection: say so; don't look for another way.

## Changelog

- **1.0.0** — initial release: find, read, download, add, change and delete
  Vault files and folders; manage Vault tags.
