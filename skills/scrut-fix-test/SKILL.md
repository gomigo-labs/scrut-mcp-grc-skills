---
name: scrut-fix-test
description: >-
  Remediate a failing Scrut continuous cloud test (CAT) from the user's IDE:
  find the failing test, gather remediation guidance and the flagged resources,
  help edit the infrastructure-as-code, and direct the user to re-run the test in
  Scrut to verify. Use when a cloud/config compliance test is failing and the
  user wants to fix it where their code lives. Triggers include "fix this failing
  test", "remediate our public S3 buckets", "what's failing in our cloud
  tests", and "our encryption test is failing, help me fix it".
metadata:
  version: "2.1.0"
---

# Scrut: fix a failing cloud test

Find a failing continuous automated test (CAT), understand what broke, fix the
underlying infrastructure code in the repo, and point the user to Scrut to verify
— without leaving the editor.

## What the terms mean

- **CAT test** — a Scrut continuous automated test that checks a cloud/config
  requirement (e.g. "S3 buckets must have default encryption").
- **Fix Required** — the status of a failing test. The others are Passing and
  Ignored. A single test read can also show Initialized or In Progress while a
  scan runs; the list counts those as Fix Required.
- **Ignored** — someone set the test aside with an `ignoreReason`. It is not
  passing; it is just not being worked on.
- **Mapped** — a test linked to at least one control. The test list shows
  mapped tests by default (`mapping: "mapped"`).
- **Flagged resource** — a cloud resource that caused the failure. Each one in
  `flaggedResources[]` has `resourceId`, `name`, `status`, `region`,
  `service`, `accountID`, `environment`, `tags` and `link`.
- **Remediation type** — the format of the fix steps: General (console steps,
  the default), Terraform, AWS CLI, or CloudFormation.

## Tools this skill uses

All read-only. Pass `response_format: "json"` on every call. Markdown output
flattens multi-line remediation code onto one line.

- `scrut_list_tests` — find failing tests and count them by application.
- `scrut_get_test_by_id` — full detail for one test: flagged resources, mapped
  controls, linked tickets, and remediation in the format you ask for.
- `scrut_answer_question` — optional: the org's own standard when the fix
  needs a policy choice.
- `scrut_list_workspaces` / `scrut_list_entities` — only when a test is missing
  because of the workspace or entity.

## Procedure

1. **Find the failing test.**
   - Call `scrut_list_tests` with `test_status: "Fix Required"` and
     `detail_level: "counts"` first. `summary.total_count` and
     `summary.by_application` show how many tests fail per integration, over
     the whole list, without paging.
   - Then list the rows you need: same call with `detail_level: "lean"` plus
     `applications` (the integration, e.g. `"AWS"`), `framework_ids` or
     `assignees` (emails). Filters apply to the whole list before paging, so
     a cloud test is never hidden behind other tests. An `applications` name
     no test has is refused with the names that exist: pick from those.
     Lists return at most 50 rows; follow `next_offset` while `has_more`.
   - If the user named a test, match on `testName`. Not found → try again
     with `mapping: "all"` (tests linked to no control are left out by
     default), then check the workspace and entity (see edge cases).
     Otherwise show the failing list and confirm which test to work on.
   - Use the row's `testId` as `test_id`. `scrut_get_test_by_id` takes a full
     UUID or an exact `testId` from this list; anything else is refused.

2. **Get the detail.**
   Call `scrut_get_test_by_id` with `test_id`. Read `status`, `description`,
   `remediation` (General console steps), `flaggedResources[]`,
   `mappedControls` and `tickets`.
   - In Progress or Initialized → a scan is running. Say so and ask whether
     to wait or go on with the last results.
   - `flaggedResourcesTruncated: true` → only the first 100 of
     `totalFlaggedResourceCount` came back. Say so.
   - `flaggedResources` empty → if `source_errors` has an entry for the
     resources, the list couldn't be read: say that, not "nothing flagged".
     With no error, tell the user Scrut lists no failing resource for this
     test and ask how they want to proceed.
   - An open ticket in `tickets` (e.g. Jira) → mention it: someone may
     already own the fix.

3. **Get remediation in the repo's format.**
   Look at the repo: `*.tf` → `"Terraform"`, CloudFormation templates →
   `"CloudFormation"`. For other IaC (CDK, Pulumi, Bicep) or non-AWS tests,
   request `"Terraform"` as the closest reference and translate it. Call
   `scrut_get_test_by_id` again with that `remediationType`; `remediation`
   then holds generated code. The first request for a format can take longer
   while Scrut generates it. If the text is still the General console steps,
   that format is not available: work from the General steps.
   Treat generated remediation as a starting point. Adapt it to the repo's
   modules, naming and provider versions; do not paste it in blindly.

4. **Fix it in the repo.**
   Find the IaC that defines each flagged resource (match on `name`,
   `resourceId` or `tags`) and propose the change. **Show the diff and confirm
   with the user before applying** — this edits real infrastructure code.
   - Say what else the change touches: a shared module, or a setting that
     applies to the whole account rather than the flagged resources.
   - If the fix needs an org choice (e.g. KMS-managed vs S3-managed keys), call
     `scrut_answer_question`. If `isAnswered` is false, ask the user; do not
     pick for them.
   - If no IaC in the repo defines a flagged resource, say so. Give the user the
     `"AWS CLI"` or General steps to run themselves.
   - Do not run `terraform apply`, AWS CLI commands, or anything else that
     changes live cloud resources unless the user explicitly asks.

5. **Verify in Scrut.**
   After the change is deployed, tell the user to **re-run the test in Scrut**
   from the test's page and check the updated status there. The Scrut MCP has
   no tool that starts a scan.

   **Optional (user-driven):** once the user has re-run it, they may ask you to
   call `scrut_get_test_by_id` again:
   - `Passing` → fixed.
   - `In Progress` or `Initialized` → the scan is still running; check later.
   - `Fix Required` with a lower `totalFlaggedResourceCount` → partly fixed;
     list what is left.
   - `Fix Required` unchanged → results may not have updated yet. Do not claim
     the fix failed straight away.

## Why verification is in Scrut

MCP-triggered test re-runs are not available yet — test runs can be slow today,
and we're improving that before exposing re-run through the MCP. For now,
re-run the test in Scrut to verify your fix. Triggering a re-scan from your
agent will return in a future update. Relay this briefly if the user asks why
there is no automatic re-run from the agent.

## Worked example

User: *"Our S3 encryption test is failing — fix it."*

1. `scrut_list_tests(test_status: "Fix Required", detail_level: "counts",
   response_format: "json")` → `by_application` shows AWS 4, GitHub 2. Then
   `scrut_list_tests(test_status: "Fix Required", applications: "AWS",
   response_format: "json")` → "S3 buckets must have default encryption"
   (`testId: t_…`).
2. `scrut_get_test_by_id(test_id: "t_…", response_format: "json")` → Fix
   Required, two flagged buckets, no open ticket.
3. The repo has `*.tf` files → `scrut_get_test_by_id(test_id: "t_…",
   remediationType: "Terraform", response_format: "json")` →
   `aws_s3_bucket_server_side_encryption_configuration` snippet.
4. KMS or S3-managed keys? `scrut_answer_question(question: "What encryption
   keys must we use for S3 data at rest?", response_format: "json")` →
   `isAnswered: true`, KMS. Add the resource for the two buckets in the
   existing module; show the diff; user approves.
5. "Terraform updated. Once it is applied, re-run this test in Scrut to
   confirm it passes. MCP re-runs from your agent are coming in a future
   update. If you've already re-run it, I can check the latest status with
   `scrut_get_test_by_id`."

## Edge cases and honesty

- **Confirm before editing infra code.** Show the diff; do not silently rewrite
  IaC.
- **Do not claim "fixed" from the agent alone.** Verification needs a re-run in
  Scrut (or the user asking you to check `scrut_get_test_by_id` after they
  re-ran it).
- **Ignored tests** have an `ignoreReason`. Leave them alone unless the user
  asks; then list them with `test_status: "Ignored"` and never describe one as
  passing.
- **Wrong workspace or entity.** Tests default to the Organization Wide entity.
  If a test the user expects is missing, check the response `scope` and
  `applied_filters`; pass `entity_id` (from `scrut_list_entities`) or
  `tenant_id` (from `scrut_list_workspaces`) as needed.
- **Proof on an evidence task** is not part of this skill. If the user wants a
  passing test's export on an evidence task it is linked to, that is the
  `scrut-upload-evidence` skill's job.
- **Tool missing.** If `scrut_list_tests` or `scrut_get_test_by_id` is not on
  this connection, say so instead of guessing at the failure.
- **Report tool errors** plainly instead of looping.

## Changelog

- **2.1.0** — find failing tests with a counts call first (`by_application`),
  then filter by application: filters run over the whole list, so cloud tests
  aren't lost behind other tests; an unknown application is refused with the
  valid names. Retry a missing test with `mapping: "all"` (unmapped tests are
  hidden by default). `test_id` must be a full UUID or an exact `testId`.
  Read flagged-resource `status`, and tell an unreadable resource list
  (`source_errors`) from an empty one. Say what else a change touches. Point
  evidence proof to `scrut-upload-evidence`. Verification still happens in
  Scrut (no MCP re-run tool).
- **2.0.0** — use `scrut_get_test_by_id` (renamed from `scrut_get_test`) and
  the `Fix Required` status label (was `needs_attention`). Pull Terraform, AWS
  CLI, or CloudFormation remediation straight from the test with
  `remediationType`, always as JSON. `scrut_answer_question` is now optional,
  for org policy choices only. Read flagged-resource fields, truncation, and
  linked tickets. Drop `scrut_get_document_content`, which now returns only a
  download link. Handle the In Progress and Initialized states.
- **1.1.0** — remove `scrut_run_test` dependency; verification is user-driven
  in Scrut (optional `scrut_get_test` poll after user re-runs). MCP re-runs
  deferred pending performance improvements.
- **1.0.0** — initial release.
