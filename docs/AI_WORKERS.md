# People and AI workers

Assign a built-in AI worker to a live ticket alongside human collaborators.
A worker uses role-specific skills and reports progress and results on the
ticket. AI Explain answers questions about project changes using the event trail.

Chrono is pre-launch. See the [engineering status](PROJECT_STATUS.md) for
provider and hosting acceptance.

## A role comes ready to use

Open **Workers → Add worker**, choose a profession and name the worker. Chrono
supplies the playbook, skills and tool selection. Configure a personal provider
key or use the managed allowance if the operator has enabled it. Assign the
worker from the ticket's details. An administrator can authorize relevant
accounts in **Connections**.

The chooser focuses on each role's deliverable. Tool accounts are managed once
in Connections; shared connector names are not repeated on every role card.
Selected-role details show its connected tools, with optional web research
available on demand.

Twelve role packages contain 41 Markdown skill modules. Each includes a persona,
working playbook, specialist methods, tool-use guidance, completion checks and
expected deliverables. Engineering has eight modules spanning implementation,
review, debugging, regression coverage, repository context, frontend, backend
and security review. The other roles have their own specialist collections.

A run starts with one skill module for its task. The worker loads further
modules from its own profession as needed.

## Different roles, different tools

| Role | Default connection selection |
| --- | --- |
| General assistant | Google Drive, web search |
| Product manager | Notion, GitHub |
| Software engineer | GitHub, Figma, web search |
| QA engineer | GitHub, Figma |
| Content writer | Notion, web search |
| Marketing specialist | HubSpot, web search |
| Research analyst | Web search, Google Drive |
| Data analyst | Google Sheets, HubSpot |
| Customer support | Zendesk, Notion |
| Sales assistant | HubSpot, Gmail |
| Operations specialist | Notion, Slack |
| Product designer | Figma, Notion |

The connection adapter uses Composio and optional Tavily search. A toolkit name
does not grant access: the service must be configured and a workspace
administrator must authorize its account. Shared toolkit actions can also differ
by profession. Real-account OAuth, permissions and provider compatibility still
need launch acceptance.

The first built-in connector capability is **read/search/analyze**. It does not
send mail, publish, change repository code, create pull requests, execute tests
or edit a Figma canvas. An owned external agent may supply additional capabilities
under its own explicit permissions. No dedicated external agent platform is
advertised as integrated.

## Assign and follow the result

Use **Suggest schedule** to review assignments for unowned tickets. Chrono
matches tasks to available workers by skill and checks their prerequisites.
The proposed assignments appear in a scenario. Apply the scenario to pass them
to Live. Existing human assignments stay in place.

A successful run moves the ticket to Done by default. Turn on **Require human
review before Done** to hold the ticket in Waiting until someone accepts the
result.

Worker profiles and activity show reported progress, written deliverables and
execution history. The runtime keeps versioned task/skill context and shared
execution limits across application replicas. Provider keys, model quality,
retention terms, spending limits and chosen-host capacity require operator setup
and acceptance. Automatic completion is not independent proof of factual quality.

![Worker activity with a synthetic QA result awaiting human review](../assets/workers.png)

This screenshot shows a local Chrono build with synthetic project data.
See [project status](PROJECT_STATUS.md) for launch and provider acceptance.
