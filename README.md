# Scrut MCP — GRC Skills

Portable [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that turn the **Scrut MCP server** into finished governance, risk, and compliance (GRC) jobs — file and approve evidence, brief leadership, answer a security questionnaire, fix a failing cloud test, run the risk register, assess vendors, take policies to published, run your Trust Portal, and organise the Vault — from whatever AI coding tool you already use.

Each skill is a self-contained folder with a `SKILL.md`. Your agent loads it on the right trigger and runs the Scrut MCP tools in the right order, so you get a named task ("run my compliance digest") instead of a bag of raw tools.

## Skills

| Skill | What it does | Say something like |
|---|---|---|
| [`scrut-upload-evidence`](skills/scrut-upload-evidence/) | Uploads a file (or attaches a link) to the correct evidence task, creates the task if none fits, and moves it on (submit for approval or mark uploaded). Also covers approving, requesting revision, No Action Needed and tidying attachments. File uploads need an agent that can run an HTTP PUT (e.g. `curl`). | "File this access review as evidence." |
| [`scrut-compliance-digest`](skills/scrut-compliance-digest/) | Summarizes program state — frameworks, controls, policies, evidence, tests — for leadership, optionally with the risk register, vendors and pending Trust Vault (Trust Portal) access requests. Read-only. | "Give me a compliance digest for the board." |
| [`scrut-answer-questionnaire`](skills/scrut-answer-questionnaire/) | Drafts questionnaire answers from your documented posture and answer library, with citations; flags gaps. | "Answer this vendor security questionnaire." |
| [`scrut-fix-test`](skills/scrut-fix-test/) | Finds a failing cloud test, pulls Terraform / CloudFormation / AWS CLI remediation, and helps fix your IaC; verify by re-running the test in Scrut (the MCP can't start a re-run yet). | "Fix our failing S3 public-access test." |
| [`scrut-manage-risks`](skills/scrut-manage-risks/) | Adds, assesses and updates risks, treats them with mitigation tasks (with proof attached), takes risks and tasks through approval, and changes risk status. | "Add these 3 risks from our threat model." |
| [`scrut-vendor-assessment`](skills/scrut-vendor-assessment/) | Onboards vendors, collects their documents, sends and reviews a security questionnaire, marks the vendor assessed, and drives vendor mitigation tasks to approval. | "Send Acme our security questionnaire." |
| [`scrut-policy-lifecycle`](skills/scrut-policy-lifecycle/) | Creates a policy, sets owners, approvers and review schedule, writes or replaces its content, fills policy variables, and submits, approves and publishes it. | "Update our access control policy and send it for approval." |
| [`scrut-trust-vault`](skills/scrut-trust-vault/) | Publishes and changes Trust Vault (your public Trust Portal) content and files, handles access requests, and manages who can see private documents. Changes go live on the portal at once. | "Approve the pending Trust Portal access requests." |
| [`scrut-vault-files`](skills/scrut-vault-files/) | Finds, uploads, files, renames, moves, tags and deletes documents in Scrut's internal Vault (not the Trust Portal). | "Put these SOC 2 reports in a Vault folder." |

## Prerequisite: connect the Scrut MCP server

These skills call the tools exposed by the Scrut MCP server, so you need it connected in your AI client first. The skills themselves are client-agnostic — they work anywhere the Scrut MCP is available.

Use the URL for the region your Scrut account is hosted in (ask your Scrut admin if unsure). Every region uses the same public OAuth Client ID, and you log in with OAuth on first connect — no API keys, no client secret.

| Region | MCP URL |
|---|---|
| US | `https://mcp.us.scrut.io/mcp` |
| India (also the default host) | `https://mcp.scrut.io/mcp` |
| EU | `https://mcp.eu.scrut.io/mcp` |
| AU | `https://mcp.au.scrut.io/mcp` |

**OAuth Client ID (all regions):** `vpubmKiuV6hrcQLBwMLyo4aVWgheoH8U`

- **Claude Code** (OAuth callback port must be `8787`; `--scope user` makes Scrut available in every project, matching skills installed in `~/.claude/skills`):
  ```bash
  claude mcp add --transport http --scope user scrut https://mcp.us.scrut.io/mcp \
    --client-id vpubmKiuV6hrcQLBwMLyo4aVWgheoH8U \
    --callback-port 8787
  ```
- **Claude Desktop / Claude.ai:** Settings → Connectors → Add custom connector. Name `Scrut`, your regional URL, and under Advanced the OAuth Client ID above (leave Client Secret empty). Connect, log in, pick your organization.
- **Cursor:** merge into the `mcpServers` object in `~/.cursor/mcp.json`:
  ```json
  { "mcpServers": { "scrut": { "url": "https://mcp.us.scrut.io/mcp", "auth": { "CLIENT_ID": "vpubmKiuV6hrcQLBwMLyo4aVWgheoH8U" } } } }
  ```
- **Codex CLI:** set `mcp_oauth_callback_port = 8788` in `~/.codex/config.toml`, then:
  ```bash
  codex mcp add scrut --url https://mcp.us.scrut.io/mcp \
    --oauth-client-id vpubmKiuV6hrcQLBwMLyo4aVWgheoH8U
  codex mcp login scrut
  ```
  If the login page's authorize URL has no `resource` parameter, add `--oauth-resource https://mcp.us.scrut.io/mcp` (same URL) to `codex mcp add`.

Swap in your region's URL in each example. **Several workspaces?** Ask your agent to list your Scrut workspaces; the skills pass the chosen `tenant_id` on every call. A workspace must be reached through its own region's URL.

## Install the skills

Skills are just folders — install them wherever your agent looks for skills.

- **Claude Code:** copy a skill folder into `~/.claude/skills/` (e.g. `~/.claude/skills/scrut-upload-evidence/`), or into a project's `.claude/skills/`, then restart.
- **Claude Desktop / Claude.ai:** zip a skill folder and upload it under Settings → Capabilities → Skills.
- **Cursor and other agents:** point the agent at this repo's [`skills/`](skills/) folder, or copy the folder you want into your project.

Every `SKILL.md` is self-contained and readable by any agent — no build step, no runtime.

## Versioning

Skill names are stable; the version lives in each `SKILL.md` frontmatter (`metadata.version`) with a changelog at the bottom of the file. Deeper capabilities bump the version — the folder name never changes, so your installs and references keep working.

## Compatibility and tool availability

The skills target the current Scrut MCP tool set (110 tools):

| Skill | Version | Scrut MCP tools it calls |
|---|---|---|
| `scrut-upload-evidence` | 3.0.0 | `scrut_search_documents`, `scrut_list_evidence`, `scrut_list_controls`, `scrut_get_control_by_id`, `scrut_get_evidence_by_id`, `scrut_list_users`, `scrut_upload_evidence`, `scrut_create_evidence`, `scrut_submit_evidence_for_approval`, `scrut_mark_evidence_as_uploaded`, `scrut_edit_evidence`, `scrut_approve_evidence`, `scrut_request_evidence_revision`, `scrut_mark_evidence_no_action_needed`, `scrut_archive_evidence_attachments`, `scrut_delete_evidence_attachments`, `scrut_edit_evidence_template`, `scrut_get_document_content`, `scrut_delete_evidence` |
| `scrut-compliance-digest` | 3.0.0 | `scrut_list_frameworks`, `scrut_list_controls`, `scrut_list_policies`, `scrut_list_evidence`, `scrut_list_tests`, `scrut_list_risks`, `scrut_list_vendors`, `scrut_list_trust_vault_access_requests` |
| `scrut-answer-questionnaire` | 1.2.0 | `scrut_answer_question`, `scrut_search_answer_library`, `scrut_search_documents`, `scrut_get_document_content` |
| `scrut-fix-test` | 2.1.0 | `scrut_list_tests`, `scrut_get_test_by_id`, `scrut_answer_question` |
| `scrut-manage-risks` | 1.0.0 | `scrut_list_risks`, `scrut_get_risk_by_id`, `scrut_create_risks`, `scrut_edit_risks`, `scrut_update_risk_status`, `scrut_delete_risks`, `scrut_submit_risks_for_approval`, `scrut_skip_risk_approval`, `scrut_approve_risks`, `scrut_request_risk_revision`, `scrut_list_risk_mitigation_tasks`, `scrut_get_risk_mitigation_task_by_id`, `scrut_create_risk_mitigation_tasks`, `scrut_edit_risk_mitigation_tasks`, `scrut_submit_risk_mitigation_tasks_for_review`, `scrut_approve_risk_mitigation_tasks`, `scrut_request_risk_mitigation_task_revision`, `scrut_complete_risk_mitigation_tasks`, `scrut_upload_risk_mitigation_task_attachment`, `scrut_delete_risk_mitigation_task_attachments`, `scrut_delete_risk_mitigation_tasks`, `scrut_list_assets`, `scrut_list_users`, `scrut_list_controls`, `scrut_get_document_content` |
| `scrut-vendor-assessment` | 1.0.0 | `scrut_list_vendors`, `scrut_get_vendor_by_id`, `scrut_create_vendors`, `scrut_edit_vendors`, `scrut_update_vendor_status`, `scrut_delete_vendors`, `scrut_upload_vendor_document`, `scrut_delete_vendor_documents`, `scrut_list_vendor_questionnaires`, `scrut_get_vendor_questionnaire_by_id`, `scrut_create_vendor_questionnaires`, `scrut_edit_vendor_questionnaires`, `scrut_send_vendor_questionnaires`, `scrut_delete_vendor_questionnaires`, `scrut_review_vendor_questionnaire_answers`, `scrut_complete_vendor_questionnaire_assessments`, `scrut_update_vendor_assessment_status`, `scrut_list_vendor_mitigation_tasks`, `scrut_get_vendor_mitigation_task_by_id`, `scrut_create_vendor_mitigation_tasks`, `scrut_edit_vendor_mitigation_tasks`, `scrut_submit_vendor_mitigation_tasks_for_review`, `scrut_approve_vendor_mitigation_tasks`, `scrut_request_vendor_mitigation_task_revision`, `scrut_upload_vendor_mitigation_task_attachment`, `scrut_delete_vendor_mitigation_task_attachments`, `scrut_delete_vendor_mitigation_tasks`, `scrut_list_users`, `scrut_get_document_content` |
| `scrut-policy-lifecycle` | 1.0.0 | `scrut_list_policies`, `scrut_get_policy_by_id`, `scrut_create_policy`, `scrut_edit_policy_details`, `scrut_edit_policy_versions`, `scrut_upload_and_edit_policy_content`, `scrut_get_document_content`, `scrut_list_policy_variables`, `scrut_update_policy_variable_values`, `scrut_submit_policy_for_approval`, `scrut_approve_policy`, `scrut_publish_policy`, `scrut_delete_policy`, `scrut_delete_policy_document`, `scrut_search_documents`, `scrut_list_users`, `scrut_list_controls` |
| `scrut-trust-vault` | 1.0.0 | `scrut_list_trust_vault_content`, `scrut_create_trust_vault_content`, `scrut_edit_trust_vault_content`, `scrut_delete_trust_vault_content`, `scrut_upload_trust_vault_file`, `scrut_list_framework_library`, `scrut_list_trust_vault_access_requests`, `scrut_get_trust_vault_access_request_by_id`, `scrut_approve_trust_vault_access_request`, `scrut_decline_trust_vault_access_request`, `scrut_add_trust_vault_user`, `scrut_update_trust_vault_user_access`, `scrut_delete_trust_vault_user_access`, `scrut_list_vendors`, `scrut_get_document_content` |
| `scrut-vault-files` | 1.0.0 | `scrut_list_vault_items`, `scrut_search_documents`, `scrut_get_document_content`, `scrut_create_vault_folders`, `scrut_upload_vault_files`, `scrut_edit_vault_items`, `scrut_delete_vault_items`, `scrut_list_vault_tags`, `scrut_manage_vault_tags` |

Any skill may also call `scrut_list_workspaces`, `scrut_get_active_workspace` or `scrut_list_entities` to pick a workspace or entity.

**Before a change, the skills check with you.** They name the workspace, the items and the change, and wait for a yes, unless you already named the exact items and change yourself. Many Scrut write tools first return a preview with a `confirmation_token`. The skill always shows you that preview and repeats the call with the token only after you agree. Where a tool takes several items at once, the skill reports each item's result, and never calls a partial result a success. If Scrut refuses a change (permissions, status rules), the skill passes the reason on and stops.

**Vendor tools are new.** `scrut-vendor-assessment` needs the vendor write tools, which reach each region with the Scrut release that ships them. If your connection doesn't list them yet, the skill tells you rather than working around it.

Every skill in the table above needs the current tool names. Earlier Scrut MCP versions exposed `scrut_upload_file`, `scrut_attach_evidence_document`, and `scrut_get_test`, which have since been replaced. **If you installed `scrut-upload-evidence` 1.x or 2.x, or `scrut-compliance-digest` or `scrut-fix-test` 1.x, replace its folder**: those versions call tools or read fields that no longer exist (upload-evidence 2.x waits for `attached: true`, which Scrut no longer returns). Your client lists the tools it currently has. If a tool a skill needs is missing, the skill tells you rather than guessing.
