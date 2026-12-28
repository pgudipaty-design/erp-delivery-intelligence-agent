# Setup and reproduction

The files are sanitized n8n JSON exports, not a one-click deployment package. The original test site and credentials are not shared. Use an n8n instance with the AI Agent, Code, HTTP Request, Data Table, OpenRouter Chat Model, and Gmail nodes available. Configure all services in a non-production environment.

## 1. Prepare Jira Cloud

1. Create three test software/Kanban projects with keys `FUSION`, `NETSUITE`, and `ROOTSTOCK`.
2. Import the matching CSV from `data/` into each project. Map Summary, Issue Type, Status, Priority, Due Date, Labels and Description. Use existing corresponding Jira statuses and confirm that Done maps to the Done status category. The files do not require actual employee or assignee identities. For exact issue-key matching in the dated sample, use new empty projects and preserve the row order; Jira assigns issue keys during import.
3. Confirm 25 issues per project and a combined total of 75. Done counts should be 11, 12 and 19 respectively.
4. Create a Jira Cloud API token and configure n8n HTTP Basic Auth: Atlassian account email and the token. Prefer restricted/read-only access appropriate to the test projects.

## 2. Import the shared intelligence workflow

In n8n, use the workflow editor's import JSON option to import `workflows/erp-project-intelligence.json`. Save the imported workflow.

Open **Search Jira Issues**:

- Replace the placeholder `https://your-jira-site.atlassian.net/rest/api/3/search/jql` with your Jira site.
- Reconnect the HTTP Basic Auth credential. The exported query uses three project keys, `maxResults=100` and the required issue fields.
- Execute the node and verify `issues`, then execute **Prepare Jira Context** and verify `totalRetrieved=75`, `isLastPage=true` and `hasMorePages=false`. The workflow rejects partial retrieval rather than automatically looping through pages.
- Create the Data Table before executing the entire workflow (see next section).

## 3. Create the persistent snapshot table

The shared workflow contains an intentionally disconnected **Create a data table** setup node. Run only that node once in a new test instance, or manually create the table `project_weekly_snapshots` with the following columns. Do not attach the creation node to the normal execution path.

| Column | n8n Data Table type |
|---|---|
| SnapshotKey | String |
| weekEnding | String |
| capturedAt | String (ISO timestamp) |
| projectKey | String |
| projectName | String |
| health | String |
| totalItems | Number |
| completedItems | Number |
| openItems | Number |
| completionPercentage | Number |
| overdueItems | Number |
| openBlockers | Number |
| criticalIssues | Number |
| healthReasons | String |
| dataSource | String |

In **Save Weekly Project Snapshots** and **Retrieve Historical Snapshots**, reselect this table from the dropdown (the exported locator value `RESELECT_SNAPSHOT_TABLE` is deliberately unusable). Retain the upsert match on `SnapshotKey`, automatic input mapping, and Return All on retrieval. The existing workflow uses project-week keys such as `FUSION_2026-12-27`; the table has not been tested for concurrent writes.

## 4. Seed simulated historical data

Import `workflows/seed-historical-snapshots.json`. In **Save Historical Snapshots**, select the same Data Table. Run once to insert the six synthetic snapshots for December 13 and 20, 2026. Verify the records are labeled `Simulated`.

Do not run the seed in a production table or over real historical records. Perform the shared intelligence workflow manual test after the table has been created. On the original December 27 test, this added three live Jira snapshots, bringing the table to nine rows. A later run assigns its actual week-ending date, so this exact three-week comparison is date-dependent.

## 5. Import and configure chat

Import `workflows/erp-delivery-agent.json`.

- Create/select an OpenRouter API credential in **OpenRouter Chat Model**. Select the intended model explicitly (the documented demo model was GPT-4.1-mini; use `openai/gpt-4.1-mini` if available). The export contains temperature 0.1 but not an explicit model selection.
- In the **Get ERP Project Intelligence** workflow tool, reselect the imported intelligence workflow rather than the placeholder reference. No input parameters are required. Confirm the sub-workflow has **When Executed by Another Workflow**.
- Leave Simple Memory at the configured 10-interaction window. Keep Chat Trigger private.
- Open the n8n test chat and ask an executive portfolio question. Inspect the tool call and verify the reply against the underlying data.
- Ask a follow-up about the Red project with memory context; then ask for unavailable budget information and confirm the agent does not invent it.

## 6. Import weekly executive reporting

Import `workflows/weekly-executive-reporting.json`.

- In **Retrieve ERP Portfolio Intelligence**, reselect the shared workflow and retain Wait for Sub-Workflow Completion.
- Configure the OpenRouter credential and explicitly select the intended model in the reporting model node.
- Create or select a Gmail OAuth2 credential in all four Gmail nodes.
- Replace `approver@example.invalid` and `test-recipient@example.invalid` with your own test inbox for all branches before running. Never begin with executive distribution lists or real client addresses.
- Retain the Red-project threshold (`currentPortfolio.redProjects > 0`) and the strict Boolean IF test for the approval response (`{{$json.data.approved}}` in expression mode). Do not introduce whitespace outside the expression or coerce the string "false" into a Boolean.
- Review the approval options (Approve / Disapprove) and configured 24-hour wait limit. Run manually first; approve one test email and disapprove a separate test email. Check the branches and mailbox.
- Verify the Schedule Trigger and instance/workflow timezone before activation; the intended reporting schedule is weekly, Sunday at 5 PM Eastern. The export has a weekly trigger at hour 17 but does not explicitly specify weekday or timezone. Set both in your instance. Leave inactive until manual testing, no-Red reporting and timeout behavior are verified.

## Reproduce the reported sample

The work item counts can be reproduced using the supplied CSVs, but the overdue calculations use the real reporting date, and weekly history uses the exact preceding week-ending dates. The supplied report is recorded for December 27, 2026. Subsequent dates or newly assigned Jira issue keys will affect output. Do not relabel simulated history as live. To create a purely date-fixed test later, adapt a separate copy of the date calculation and fixture dates; no such change is part of these exported workflows.

## Export sanitation

The JSON copies retain the original nodes, connections, business JavaScript, prompts and approval conditions. Private account bindings, original workflow/version/instance metadata, webhook IDs, cached instance URLs, and hard-coded Jira host/email recipients were removed or replaced. All workflows were marked inactive. One typo in the Jira HTTP header name was corrected from `Acept` to `Accept`; this does not change the business logic. Importing requires reselecting credentials, references, and model choices. Original n8n workflows remain untouched.

## Reference

- [n8n workflow import/export documentation](https://docs.n8n.io/workflows/export-import/)
- [Jira Cloud REST API: issue search](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-search/)
