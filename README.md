# ERP Delivery Intelligence Agent

**The Gen Academy — Mastering Agentic AI, Week 3, Project 3C (Intelligent Project Status Agent)**  
**Build track:** n8n low-code

An ERP portfolio intelligence agent for a Chief Delivery Officer or PMO. It retrieves Jira work items, calculates project delivery metrics, compares weekly snapshots, and provides conversational status analysis. A separate weekly reporting workflow generates an executive report and requests human approval before sending a Red-project escalation.

This is a working proof of concept constructed using an actual Jira Cloud test site with **synthetic** project records. Historical snapshots for December 13 and 20, 2026 are simulated, not production history.

## Architecture

```mermaid
flowchart TD
    C["Chat trigger"] --> A["AI agent: OpenRouter model + session memory"]
    A -->|Tool call when required| T["Reusable ERP Project Intelligence Tool"]
    T --> J["Jira Cloud: read issues"]
    J --> K["Normalize and calculate KPIs / health"]
    K --> U["Upsert current project-week rows"]
    U --> D[("n8n Data Table: project_weekly_snapshots")]
    S["One-time historical seed"] --> D
    D --> W["Read snapshots and calculate trends"]
    W --> R["Structured portfolio intelligence"]
    R --> A
    A --> Q["Grounded chat response"]
    M["Manual or weekly schedule trigger"] --> T
    R --> B["Basic LLM Chain: format weekly report"]
    B --> I{"Any Red projects?"}
    I -->|No| N["Routine weekly report"]
    I -->|Yes| G["Gmail approval request"]
    G --> H{"Explicit approval?"}
    H -->|Yes| E["Send escalation email"]
    H -->|No| X["Send non-approval notice"]
```

The single conversational agent has one callable workflow tool. The underlying workflow uses read-only Jira access and controlled writes to its own snapshot table. Delivery metrics and escalation conditions are deterministic; the LLM interprets evidence and formats the report. No workflow modifies Jira issues.

## Repository contents

| Path | Purpose |
|---|---|
| [workflows/erp-project-intelligence.json](workflows/erp-project-intelligence.json) | Shared sub-workflow: Jira search, metrics, snapshots and week-over-week trends |
| [workflows/seed-historical-snapshots.json](workflows/seed-historical-snapshots.json) | One-time simulated historical snapshot generation |
| [workflows/erp-delivery-agent.json](workflows/erp-delivery-agent.json) | Chat agent, OpenRouter model, conversation memory and workflow tool |
| [workflows/weekly-executive-reporting.json](workflows/weekly-executive-reporting.json) | Weekly report, risk check, Gmail approval and both outcomes |
| [data/](data/) | Three 25-row CSVs for Oracle Fusion, NetSuite and Rootstock |
| [docs/sample-weekly-report.md](docs/sample-weekly-report.md) | Sample portfolio reporting output and source limitations |
| [docs/setup.md](docs/setup.md) | Step-by-step import, data table schema and testing |

## Data and logic

Three Jira projects contain 25 work items each: FUSION (Oracle Fusion), NETSUITE (NetSuite), and ROOTSTOCK (Rootstock). The 75 synthetic records cover milestones, tasks, stories, epics, risks, blockers and defects. See the CSVs for source summaries, dates, priorities, labels and descriptions.

- Completion: Jira work items in the Done status category divided by total work items. This is not effort-weighted completion.
- Overdue: incomplete items whose due date precedes the current reporting date (America/New_York).
- Red: overdue blockers, critical issues or milestones. Amber: other open blockers, critical issues or overdue items. Green: none of these thresholds breached. Unknown: no project records retrieved.
- Critical issues are incomplete Highest-priority items. Blockers and milestones use their corresponding labels. Counts can overlap.
- Weekly history: persistent project-level snapshots keyed by project and Sunday week-ending date. Repeated sequential runs update the same key; chat retrieval also refreshes this week's snapshot.
- Conversation memory: n8n Simple Memory with a 10-interaction window. It is separate from persistent business history.

## Example results

As of the **December 27, 2026 test run**, the live Jira test site returned 75 items: 42 completed, 33 open, 6 overdue, 1 open blocker and 2 critical issues.

| Project | Completion | Health | Overdue |
|---|---:|---|---:|
| Oracle Fusion | 44% (11/25) | Red | 5 |
| NetSuite | 48% (12/25) | Red | 1 |
| Rootstock | 76% (19/25) | Green | 0 |
| **Portfolio** | **56% (42/75)** | **2 Red, 1 Green** | **6** |

Relative to the simulated December 20 snapshot, completion increased by 6.67 percentage points, five more work items were completed, and one more project became Red. The source dates and risks are described in the [sample weekly report](docs/sample-weekly-report.md).

Recommended chat questions:

1. Give me an executive portfolio summary with project health and weekly progress.
2. Of the two Red projects, which should I prioritize as Chief Delivery Officer, and why? Include Jira issue references.
3. Compare the three projects for December 13, 20 and 27, including completion, health, blockers and overdue items.
4. Show overdue milestones, baseline and forecast dates, and forecast slippage. Do not infer missing dependencies.
5. Why is Oracle Fusion Red? Identify the evidence from individual Jira issues.
6. What is the budget variance across these projects? (Expected: acknowledge that financial data is unavailable.)

## Getting started

Follow the [setup instructions](docs/setup.md). Import the intelligence workflow first, then the historical seed, chat agent and reporting workflow. Configure **your own** Jira, OpenRouter and Gmail credentials, reselect the created Data Table and shared workflow links, and use test email addresses. All exported workflows are deliberately inactive and stripped of account-specific credential references.

## Validation and limitations

Manual tests verified portfolio metrics, three-week trend comparisons, issue-level evidence, a grounded response to an unavailable financial question, sequential snapshot upsert behavior, and approval/disapproval branch routing after fixing a Boolean-expression whitespace issue. The example report is a dated demonstration, not a promise that running the workflow today will return the same overdue items or historical weeks.

- Pagination detects and stops incomplete Jira retrieval; automatic continuation and retry are not implemented.
- Historical records are project-level snapshots, not issue-level sprint history. Kanban weekly periods are used instead of actual sprints. The system cannot prove continuous blocker status across multiple sprints.
- Historical health values are manually simulated; they are not independently reconstructed from historical Jira issues.
- An issue-specific explanation sometimes confused forecast slippage with elapsed overdue days. Forecasts and recommendations are not commitments.
- No-Red routine reporting, timeout, Jira outage, concurrent upsert, and unattended scheduled execution have not all been validated end-to-end.
- The sanitized copies are statically checked for JSON validity and preservation of workflow connections/logic. They require instance configuration and a fresh n8n test; they have not been re-imported and executed here.

## AI-assisted development

ChatGPT helped scope the application, develop synthetic data, generate and refine the Code-node JavaScript, engineer the agent prompts, and diagnose approval routing. Workflow orchestration was configured and tested in n8n. The graph, code and prompt configuration are included as exported JSON.

## Security

Use n8n Credentials for authentication. Never commit API keys, OAuth tokens, exported credential files, live client data, actual email recipients or a real `.env` file. The supplied instance references and recipients are intentionally placeholders; the public copies do not contain the original credential bindings. Keep the chat private and the weekly workflow inactive until approved test configuration is complete.
