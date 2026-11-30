# Keboola CRM Plugin for Claude Code

A Claude Code plugin that helps sales reps, managers and CS teams work in the
Keboola CRM through the `crm` CLI: role skills (`sales`, `manager`, `cs`) and
task skills from account research to deal close, orders, invoicing and revenue
analytics.

## Prerequisites

- [Claude Code](https://claude.ai/code)
- Access to a Keboola CRM instance and its web app URL (ask your CRM admin)
- [uv](https://docs.astral.sh/uv/) to install the CLI

## Setup

### 1. Install the CRM CLI

```bash
uv tool install <crm-app-url>/downloads/keboola_crm_cli-<VERSION>-py3-none-any.whl
```

`<crm-app-url>` is the base URL of the Keboola CRM web app.

### 2. Create a token and configure the CLI

Create a Personal Access Token in the CRM web app: **Settings > MCP & API >
Advanced > Create Token**. Then:

```bash
crm config init --api-url <crm-app-url> --api-token <PAT>
```

Run `crm config init` with no options to be prompted instead. The CLI also
reads `CRM_API_URL` / `CRM_API_TOKEN` from the environment; the config file is
`~/.crm.yaml`.

### 3. Verify

```bash
crm doctor     # connectivity and token
crm auth me    # who you are: roles and permissions
```

If a command fails later, run `crm doctor` first.

### 4. Install the plugin

In Claude Code:

```
/plugin marketplace add keboola/crm-plugin
/plugin install keboola-crm
```

`keboola/crm-plugin` is the public distribution repo, synced from the CRM
monorepo on every CRM release. Update with:

```
/plugin marketplace update
/plugin update keboola-crm
```

Contributors can load the plugin from a checkout instead:
`claude --plugin-dir ./plugins/keboola-crm`.

## CLI reference

Every `crm` command and flag is documented in the generated reference, which
ships with the CLI:

```bash
crm docs                    # group index
crm docs --group orders     # one group
crm docs --search renew     # search commands
crm <command> --help
```

The same reference is in the repository at `docs/reference/cli.md`. This README
deliberately keeps no command list of its own.

## Skills

The `skills/` directory is the source of truth; this list mirrors it. Every
skill is invoked as `/keboola-crm:<name>`, or picked automatically from its
description.

| Skill | What it does |
|---|---|
| `/keboola-crm:account-research` | Research and enrich an account: AI research, registry lookup, firmographics, stakeholders, segment |
| `/keboola-crm:alerts-triage` | List, resolve and reopen alerts; routing; daily triage routine |
| `/keboola-crm:architecture-brief` | Contributors only: planning brief for a coding task in the CRM repo (not in the public build) |
| `/keboola-crm:competitive-intel` | Battlecards and pre-call competitive briefs |
| `/keboola-crm:cs` | Customer success role: handovers, onboarding, health, business reviews, renewals |
| `/keboola-crm:data-explorer` | Ad-hoc views and dashboards over CRM data from natural language |
| `/keboola-crm:deal-review` | Full deal review before a stage gate or management review |
| `/keboola-crm:discount-approval` | Request, approve or reject discounts through the tiered approval chain |
| `/keboola-crm:forecast-attainment` | Attainment against assigned targets, coverage, assigning targets |
| `/keboola-crm:invoice-management` | Invoices mirrored from ABRA Flexi / Xero: payments, aging, credit notes, export |
| `/keboola-crm:invoicing-watch` | Finance operations: read-only check of Keboola's own invoicing (not in the public build) |
| `/keboola-crm:log-activity` | Log or correct a meeting or call: people met, real date, edits in place |
| `/keboola-crm:loss-analysis` | Structured loss analysis when a deal is lost |
| `/keboola-crm:manager` | Sales manager / VP role: team pipeline, forecast, approvals, coaching |
| `/keboola-crm:meddpicc-review` | MEDDPICC audit with scoring, gaps and the champion test |
| `/keboola-crm:new-opportunity` | Create and qualify a new opportunity |
| `/keboola-crm:pipeline-review` | Pipeline health, stalled deals, forecast categories |
| `/keboola-crm:plaud-crm-call-import` | Import a Plaud recording as a `call` activity with a structured write-up |
| `/keboola-crm:prep-meeting` | Prepare for a customer meeting: context, gaps, agenda |
| `/keboola-crm:revenue-analytics` | ARR, waterfall, NRR, cohorts, forecast accuracy, rep performance |
| `/keboola-crm:sales` | Sales rep role: daily routine, meetings, MEDDPICC evidence, closing, orders |
| `/keboola-crm:stage-transition` | Check stage requirements and advance a deal |
| `/keboola-crm:territory-management` | Territories, account assignment, reassignment requests |
| `/keboola-crm:weekly-changelog` | Contributors only: preview and regenerate the weekly changelog (not in the public build) |

Business rules — stage probabilities, discount tier ceilings, alert windows,
stage requirements — are server configuration. The skills read them from the
CRM instead of restating them, so they stay correct when the configuration
changes.

## Notes for agents using the CLI

- Share CRM links from the `url` field. `crm accounts get/list/search` and
  `crm activities list/get/log/update` return `url`, the absolute web-app link to
  that account or activity (an activity opens on its account's timeline). Give
  the user that value verbatim; never assemble a link from the CRM URL and an ID.
  An activity with no account has `url: null` and cannot be opened in the web app.
- Always use CLI commands rather than direct API calls.

## License

MIT
