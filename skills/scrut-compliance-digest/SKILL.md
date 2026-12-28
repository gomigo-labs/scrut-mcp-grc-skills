---
name: scrut-compliance-digest
description: >-
  Produce a leadership-ready snapshot of the organization's compliance program
  from Scrut. Use when the user wants a current-state summary for a board
  update, standup, exec review, or "are we on track" check across frameworks,
  controls, policies, evidence and continuous tests, optionally with the risk
  register, vendors and Trust Vault access requests. Triggers include
  "compliance digest", "where does our SOC 2 program stand", "give me a board
  update on compliance", "how many policies are still in draft", and "what's
  waiting for approval".
metadata:
  version: "3.0.0"
---

# Scrut: compliance digest

Assemble a concise, paste-ready status summary of the compliance program:
readiness and next audits, program counts, what is stale or waiting, and,
when useful, risks, vendors and Trust Vault requests. **Read-only: this skill
never changes anything in Scrut.**

## What the terms mean

- **Framework** — a standard the org pursues (SOC 2, ISO 27001, …):
  `frameworkName`, `nextAuditDateIso` (a scheduled audit, today or later) and
  `lastAuditDateIso` (the latest finished one). Readiness is
  `compliancePercentage.percentage`: `compliantControls` out of
  `compliantControls` + `nonCompliantControls` (controls with linked
  artifacts), as on Scrut's Frameworks page. `totalControls` and
  `notApplicableControls` complete the picture; `policiesPublished`,
  `evidenceUploaded` and `automatedTests` are the other progress blocks.
- **Control status** — Compliant, Non Compliant, Not Applicable.
- **Policy status** — Not Uploaded, Draft, Pending Approval, Approved, Needs
  Review, Published.
- **Evidence status** — Not Uploaded, Draft, Pending Approval, Needs
  Revision, Uploaded, Needs Attention.
- **Review due** — policies and evidence carry a `nextReviewDate`; summaries
  bucket it in `by_review_due` (Overdue, Due this month, On track, Not set).
  Evidence past its review date is **stale**.
- **Test status** — an automated or cloud test is Passing, Fix Required
  (failing, or a scan still running) or Ignored.
- **Risk register** — risks with a `status` grouped as Active (Open,
  Assessed), Treatment Workflow and Completed (Treated, Closed), scored with
  the workspace's own inherent and residual scores and levels.
- **Vendor** — a third party in Vendor Risk Management with an assessment
  status (Not Assessed, In Progress, Assessed, Needs Attention) and risk
  levels (Critical, High, Medium, Low, Not Available).
- **Trust Vault access request** — someone asking to see the public trust
  portal's documents; pending until approved or declined.
- **Scope** — every response has a `scope` block (`organizationName`,
  `tenantId`, `environment`, `region`, `entity`) naming the workspace.

## Tools this skill uses

All read-only. Pass `response_format: "json"` and, where the tool has it,
`detail_level: "counts"`: the response then holds a `summary` computed over
**every** matching item and no rows, so there is nothing to page through.

- `scrut_list_frameworks` — frameworks, audit dates and readiness.
- `scrut_list_controls`, `scrut_list_policies`, `scrut_list_evidence`,
  `scrut_list_tests` — program counts by status and review due.
- Optional sections: `scrut_list_risks` (risk register), `scrut_list_vendors`
  (vendors), `scrut_list_trust_vault_access_requests` (pending requests).
- `scrut_list_workspaces` / `scrut_list_entities` — only when the user has
  several workspaces or asks about one entity (product or business unit).

## Procedure

1. **Set scope.**
   - **Workspace:** on `tenant_required`, or when the user names a company,
     run `scrut_list_workspaces`, confirm, and pass `tenant_id` on every call.
   - **Entity:** if the user names a product or business unit, run
     `scrut_list_entities` and pass its `entity_id` on the list calls.
   - **Framework:** `scrut_list_frameworks` (`limit` max 50; follow
     `next_offset` while `has_more`). Match on `frameworkName`, keep its
     `frameworkId`; several matches (SOC 2 Type I and II) → ask. Otherwise
     cover every framework returned.

2. **Core counts** — one `detail_level: "counts"` call each, with
   `framework_ids: [<frameworkId>]` when scoped to one framework:
   - `scrut_list_controls` → `summary.total_count`, `summary.by_status`.
   - `scrut_list_policies` → `total_count`, `by_status`, `by_review_due`,
     `excluded_by_relevance`.
   - `scrut_list_evidence` → the same four.
   - `scrut_list_tests` → `total_count`, `by_status`.

   A status missing from a `by_*` bucket means 0.

3. **Optional sections** — one counts call each (no `framework_ids`; these
   tools don't take it). Add a section when the user asks for it or for a
   full program view, or when it has something to flag.
   - **Risks:** `scrut_list_risks(detail_level: "counts")` → `total_count`,
     `by_status_group`, `by_review_due["Overdue"]`, and `by_score_level`,
     whose keys read `"residual · <score> · <level>"` — use the workspace's
     own level names (e.g. High, Critical); never assume them. Don't pass
     `risk_status`: every count is after all filters.
   - **Vendors:** `scrut_list_vendors(detail_level: "counts")` →
     `total_count` (Active and Prospective by default),
     `by_assessment_status`, `by_residual_risk`. For overdue assessments, a
     second counts call with `next_assessment_date: "overdue"` →
     `total_count`.
   - **Trust Vault:** `scrut_list_trust_vault_access_requests(detail_level:
     "counts")` → `summary.by_status.pending`.
   - **Waiting for approval:** already in the core counts —
     `by_status["Pending Approval"]` on policies and evidence (and on risks,
     if that section is in).

4. **Compute the numbers.**
   - **Next audit** per framework from `nextAuditDateIso`; `null` → none
     scheduled (say so; never invent a date).
   - **Readiness** from `compliancePercentage.percentage`; `null` → "no
     data", not 0%.
   - **Non-compliant controls:** `controls.by_status["Non Compliant"]`.
   - **Policies in Draft:** `policies.by_status["Draft"]`; past review:
     `policies.by_review_due["Overdue"]`.
   - **Stale evidence:** `evidence.by_review_due["Overdue"]` (tasks never
     uploaded have no review date, so they are not counted here; they are
     `by_status["Not Uploaded"]`, missing evidence).
   - **Failing tests:** `tests.by_status["Fix Required"]`.
   - To **name** the items behind a number, list with `detail_level: "lean"`
     and the matching filter (`policy_status: "Draft"`,
     `next_review_date: "overdue"`, `evidence_status: "Pending Approval"`,
     `test_status: "Fix Required"`, `review_date: "overdue"` on risks,
     `next_assessment_date: "overdue"` on vendors). Lists return at most 50
     rows per call; name the top few, don't page through everything.

5. **Write the digest.** Head it with `scope.organizationName`, the entity if
   one was selected, and today's date. Lead with readiness (frameworks, next
   audits, percentages), then the counts, then any optional sections in one
   line each, then **"What to watch"** (2–3 lines on the biggest gaps). Say
   in one clause what the counts cover (e.g. "in-scope controls; 12 Not
   Relevant evidence tasks excluded", from `excluded_by_relevance`). Keep it
   tight; it should paste straight into a doc, email or Slack.

## Worked example

User: *"Give me a compliance digest for the board, with risks and vendors."*

1. `scrut_list_frameworks` (json) → SOC 2 (`nextAuditDateIso` 2027-02-10…,
   `percentage` 87) and ISO 27001 (2027-05-04…, 74); Acme.
2. Counts: 142 controls (Non Compliant 12); 31 policies (Draft 4, Pending
   Approval 2, Overdue 1, `excluded_by_relevance` 3); 210 evidence (Pending
   Approval 5, Overdue 6, `excluded_by_relevance` 12); 58 tests (Fix
   Required 3).
3. Risks: 40 (`by_status_group` Active 9, Treatment Workflow 14, Completed
   17), Overdue reviews 2, `"residual · Impact x Likelihood · High"` 3.
   Vendors: 25 (Not Assessed 4), 2 overdue assessments.
4. Output:
   > **Acme compliance snapshot — 24 Dec 2026**
   > - SOC 2 — 87% of controls compliant, next audit **10 Feb 2027**;
   >   ISO 27001 — 74%, next audit **4 May 2027**.
   > - 142 in-scope controls · 31 policies · 210 evidence tasks · 58 tests
   >   (3 policies and 12 evidence tasks marked Not Relevant excluded).
   > - **12 controls non-compliant**, **4 policies in Draft**, **6 evidence
   >   tasks past review**, **3 tests need fixing**; 2 policies and 5
   >   evidence tasks await approval.
   > - Risks: 40 (9 active, 14 in treatment); 3 high residual; 2 reviews
   >   overdue. Vendors: 25 (4 not assessed); 2 assessments overdue.
   >
   > **What to watch:** close the 12 non-compliant controls and finalize the
   > 4 Draft policies before the SOC 2 audit; refresh the 6 stale evidence
   > tasks; review the 3 high residual risks.

## Edge cases and honesty

- **Never invent numbers.** If a call fails, say which part is unavailable
  instead of estimating.
- **Say what the defaults cover.** Controls default to In Scope. Policies and
  evidence default to Relevant: their summaries already leave Not Relevant
  items out, and `excluded_by_relevance` says how many. Tests default to the
  Organization Wide entity, to tests mapped to a control (`mapping`), and to
  automated and cloud tests only. Vendors default to Active and Prospective;
  access requests to pending. `applied_filters` echoes these.
- **Framework counts are workspace-wide.** `entity_id` on
  `scrut_list_frameworks` only narrows which frameworks are listed. For
  restricted roles a note may say the percentage and control counts don't add
  up exactly; pass that on.
- **Risk data** can be up to 60 seconds old; level names are configured per
  workspace.
- **A section's call refused, or its tool missing.** Any refusal (reason
  `module_not_in_plan`, a permission error, or another Scrut error), or a
  list tool absent from this connection, means that section is unavailable:
  leave it out and say so if the user asked for it. Never estimate it.
- **Empty results** may mean the wrong workspace, region or entity, or a role
  that limits what the user sees. Check `scope` and say so instead of
  reporting "0". `tenant_region_mismatch` (or `availableHere: false` in
  `scrut_list_workspaces`) means another region's Scrut MCP URL is needed;
  the agent cannot switch regions itself.
- **Read-only.** If the user asks to approve, submit or change something,
  say this digest only reports, and leave the change to the matching Scrut
  skill or tool on the user's explicit request.
- **Summarize, don't dump.** The output is a digest; don't paste raw lists.

## Changelog

- **3.0.0** — add optional sections from counts summaries: risk register
  (`scrut_list_risks`: status groups, overdue reviews, residual levels),
  vendors (`scrut_list_vendors`: assessment status, residual risk, overdue
  assessments), pending Trust Vault access requests
  (`scrut_list_trust_vault_access_requests`), and items awaiting approval.
  Correct readiness: `percentage` is compliant ÷ (compliant + non-compliant),
  not ÷ all controls. Stale evidence now comes from `by_review_due` in the
  main counts call (no second call); never-uploaded tasks have no review
  date. State relevance exclusions from `excluded_by_relevance`; note the
  tests `mapping` default, `lastAuditDateIso`, and plan refusals.
- **2.0.0** — use `detail_level: "counts"` summaries (computed over the full
  set) instead of paging every list. Read the new fields: `status` (was
  `policyStatus` / `evidenceStatus`), `nextReviewDate` and the
  `next_review_date: "overdue"` filter (was `reviewDate`; never-uploaded items
  are no longer counted as stale), test status `Fix Required` (was
  `needs_attention`), `nextAuditDateIso`, and framework readiness percentages.
  Match frameworks on `frameworkName` (`shortKey` was removed). Add
  non-compliant control counts and workspace, entity, and `scope` handling.
- **1.0.0** — initial release: framework/control/policy/evidence/test snapshot
  with next-audit dates, draft/stale/failing counts, and a "what to watch".
