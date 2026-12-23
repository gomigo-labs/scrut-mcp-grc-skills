---
name: scrut-answer-questionnaire
description: >-
  Draft answers to a security questionnaire the organization received, from
  its compliance posture in Scrut, with the sources per answer and an explicit
  gap flag when Scrut isn't confident. Use when the user pastes or points at a
  set of security questions they must answer (a customer's vendor security
  review, CAIQ, DDQ, RFP security section). Triggers include "answer this
  questionnaire", "fill this vendor security review we received", "respond to
  these security questions", "check our answer library for this", and "draft
  an answer to this from our compliance posture".
metadata:
  version: "1.2.0"
---

# Scrut: answer a security questionnaire

Turn a list of security questions into drafted answers grounded in the org's
documented posture, each with its sources, and honestly flag anything Scrut
cannot confidently answer. **Never fabricate an answer.**

## How this works

Each answer comes from one of two Scrut sources, never from the agent's own
knowledge:

- **`scrut_answer_question`** asks Scrut's backend to answer one question.
  Scrut runs the retrieval and answer synthesis (RAG) over the org's knowledge
  base (policies, Trust Vault, product documentation) and returns a finished
  answer. The MCP runs no model here.
- **`scrut_search_answer_library`** finds answers the org's reviewers
  approved before, so a question answered last quarter gets the same vetted
  wording.

This skill answers questionnaires the org **received**. To assess a vendor
(send or review a questionnaire for a third party), use the
`scrut-vendor-assessment` skill instead.

## What the terms mean

- **`scrut_answer_question`** returns `answer` (text or null), `references[]`
  (the sources Scrut grounded it on) and `isAnswered` (`false` = Scrut was
  **not** confident). `type` is an optional scope hint (e.g.
  `"product-document"`); omit it unless the user wants to narrow the scope.
- **Answer library** — the bank of approved question → answer pairs.
  `scrut_search_answer_library` matches `query` as a case-insensitive
  substring of the question **or** answer text and returns entries with
  `answerId`, `question`, `answer`, `source` and `addedOn`.
  It pages (`limit` max 200; `offset = next_offset` while `has_more`).
- **`scope`** — every response names the workspace it answered from
  (`scope.organizationName`, `scope.tenantId`). Answers must come from the
  workspace of the company answering the questionnaire.

## Tools this skill uses

All read-only. Pass `response_format: "json"` so references and entries
arrive whole.

- `scrut_answer_question` — the main source, one call per question.
- `scrut_search_answer_library` — previously approved answers.
- `scrut_search_documents` + `scrut_get_document_content` — optional: find a
  cited policy and quote it verbatim when the user asks (see step 5).
- `scrut_list_workspaces` — only to pick the workspace when the user has
  several.

## Procedure

1. **Confirm the workspace.** It must belong to the company **answering** the
   questionnaire, not the customer who sent it. If the user has several
   workspaces (a call returns `tenant_required`, or it is unclear who is
   answering), run `scrut_list_workspaces`, confirm, and pass that
   `tenant_id` on every call. Check `scope.organizationName` on the first
   answer.

2. **Split the questionnaire into questions.** Keep the numbering so answers
   map back. For a long questionnaire, say the question count first and
   report progress in batches.

3. **Answer each question with `scrut_answer_question`** (`question`, plus
   `type` only if asked). Read `answer`, `references` and `isAnswered`.

4. **Check the answer library** when the user asks for approved wording, or
   when `scrut_answer_question` was not confident. Call
   `scrut_search_answer_library` with a short, distinctive term from the
   question (`"encrypt"`, `"penetration test"`), not the whole sentence: a
   long query rarely matches. Use an entry only if its `question` asks the
   **same thing**; a related entry is not an answer. Use its `answer`
   verbatim and note its `addedOn`: an old entry may be out of date.

5. **Optional: quote a cited policy.** If the user wants verbatim policy
   text, find the policy with `scrut_search_documents` (`policies[]`: `id`,
   `name`) and read it with `scrut_get_document_content` (`document_id`,
   `document_type: "policy"`). Only policies written in Scrut's editor come
   back as `html` you can quote; uploaded files return a download link only
   and their `text` is always empty. Never quote a document you could not
   read, and never paste download links into answers.

6. **Decide coverage per question — the core of the skill.**
   - **Answered (Scrut):** `isAnswered` is `true`, `answer` is not empty,
     and `references` is not empty. Use the `answer`; cite its `references`.
   - **Answered (library):** an entry asks the same question. Use its
     `answer`; cite "answer library" with `answerId` and `addedOn`.
   - **Needs human:** neither. **Do not write an answer.** Mark it for a
     human; you may list document names from `scrut_search_documents` as
     places a reviewer could look, clearly labelled as leads, not answers.

7. **Assemble the output.** Per question: the question, the drafted answer
   (or "needs human — Scrut not confident"), its sources, and the coverage
   flag. End with a one-line summary (e.g. "30 answered by Scrut, 4 from the
   answer library, 6 need a human").

## Worked example

User: *"Answer this customer security questionnaire from our compliance
posture."* — includes *"Do you encrypt customer data at rest?"* and *"Do you
run annual penetration tests?"*

1. One workspace; `scope.organizationName` on the first answer is "Acme", the
   company answering.
2. Two questions.
3. `scrut_answer_question(question: "Do you encrypt customer data at rest?",
   response_format: "json")` → `isAnswered: true`, `answer: "Yes — customer
   data is encrypted at rest using …"`, `references: [ …Encryption Policy… ]`
   → **answered (Scrut)**.
4. The penetration-test question comes back `isAnswered: false`.
   `scrut_search_answer_library(query: "penetration test", response_format:
   "json")` → one entry whose `question` is "Do you perform penetration
   testing at least annually?" (`answerId: …`, `addedOn` 2026-09-02) →
   **answered (library)**, its answer used verbatim.
5. Output: both answers with their sources and flags; "1 answered by Scrut,
   1 from the answer library, 0 need a human".

## Edge cases and honesty (non-negotiable)

- **Never fabricate.** An unanswered question is a correct, useful result; a
  made-up answer is a trust failure. Honor `isAnswered: false`, and never
  stitch an answer together from fragments of documents or library entries.
- **Cite every answer.** Ship the `references` or the library entry with each
  answer; never present an answer without a source.
- **Answer per question.** One `scrut_answer_question` call per question, so
  each answer's confidence and sources stay attributable.
- **Right workspace only.** Never answer one company's questionnaire from
  another workspace. If `scope.organizationName` is not the company
  answering, stop and ask.
- **Library entries are as good as their date.** If an entry is old or
  conflicts with `scrut_answer_question`'s confident answer, show both and
  let the user choose.
- **Availability:** if `scrut_answer_question` isn't on this connection, say
  so; this skill depends on it and must not fall back to guessing. A missing
  library or document tool only removes that step.

## Changelog

- **1.2.0** — add `scrut_search_answer_library` as a second source for
  previously approved answers (same-question entries only, used verbatim with
  `answerId` and `addedOn`); add an optional step to quote a cited policy via
  `scrut_search_documents` and `scrut_get_document_content` (editor policies
  return `html`; files return a link only, no text). Coverage now
  distinguishes Scrut and library answers. Point vendor assessments to
  `scrut-vendor-assessment`. `scrut_answer_question` is unchanged.
- **1.1.0** — confirm the workspace (`tenant_id`, `scope`) before answering;
  request `response_format: "json"` so references come back whole. Update the
  out-of-scope notes: `scrut_get_document_content` now returns a download link
  only, and `scrut_search_documents` exists for finding documents.
- **1.0.0** — initial release: per-question drafting via `scrut_answer_question`,
  with confidence-based gap flagging, cited sources, and a strict
  no-fabrication policy.
