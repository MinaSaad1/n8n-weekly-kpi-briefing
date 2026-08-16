# n8n Weekly KPI Briefing

![n8n](https://img.shields.io/badge/n8n-template-EA4B71?logo=n8n) ![Postgres](https://img.shields.io/badge/Postgres-source-4169E1?logo=postgresql&logoColor=white) ![Schedule](https://img.shields.io/badge/Trigger-Schedule-555) ![License](https://img.shields.io/badge/License-MIT-yellow.svg)

> Stop pulling the same Monday morning numbers by hand. A scheduled n8n workflow runs your KPI queries, formats the digest, and hands off to Slack, email, or wherever you actually read.

> Part of the **[n8n-ai-agents catalog](https://github.com/MinaSaad1/n8n-ai-agents)** — see the catalog for shared [architecture principles](https://github.com/MinaSaad1/n8n-ai-agents/blob/main/docs/architecture-principles.md), [security framework](https://github.com/MinaSaad1/n8n-ai-agents/blob/main/docs/security-framework.md), and [output conventions](https://github.com/MinaSaad1/n8n-ai-agents/blob/main/docs/output-conventions.md) every template in the collection follows.

![Cover](screenshots/cover.png)

---

## What it does

- Runs on a cron schedule (default: Mondays at 06:00) and never misses
- Loops through a list of KPI queries you define once and forget
- Hits your Postgres database, aggregates the results, and formats them as HTML + plain text
- Posts the digest to Slack, emails it, and logs every run to a Google Sheet
- Optional: drop in a Claude HTTP node for two-sentence trend commentary

## Architecture

```
Every Monday 06:00
        │
        ▼
Define KPI Queries  ─── Set node, array of {label, sql}
        │
        ▼
Split KPIs  ─── one execution per KPI
        │
        ▼
Run KPI Query  ─── Postgres executeQuery
        │
        ▼
Aggregate Results  ─── recombine outputs
        │
        ▼
Format Briefing  ─── Code node, builds HTML + plain text
        │
        ├──▶ Slack Post Briefing  ─── posts the plain-text digest
        ├──▶ Email Send Briefing  ─── sends the HTML version
        └──▶ Log Run to Sheets  ─── appends a timestamped row
```

Nine nodes plus a sticky README. No sub-workflows, no AI by default. Earlier versions
of this template stopped at `Format Briefing` and left the delivery node to you. It now
ships wired end to end, so you can import it and see a real run before deciding what to
change. Delete whichever of the three delivery branches you do not want.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full component breakdown.

## Requirements

- **n8n** ≥ 1.78 (cloud or self-hosted)
- **Postgres** (or any SQL warehouse n8n's database nodes support — swap the node type if needed)
- **Read-only DB role** for the workflow's credential
- **Delivery accounts**: a Slack bot token, Gmail OAuth2, and a Google Sheet (drop any branch you do not want)
- **Optional**: an OpenRouter or Anthropic API key if you want AI commentary on the numbers

## Quickstart

### 1. Clone

```bash
git clone https://github.com/MinaSaad1/n8n-weekly-kpi-briefing.git
cd n8n-weekly-kpi-briefing
```

### 2. Confirm your data is reachable

You'll need a Postgres database with at least one table the workflow can query. The included sample queries are placeholders against a Bahrain pharmaceutical reference list — replace them with your own. See [`docs/SETUP.md`](docs/SETUP.md) for how to expose KPI tables safely.

### 3. Import the workflow into n8n

1. n8n → **Workflows** → **Import from File**
2. Select [`workflows/01-weekly-kpi-briefing.json`](workflows/01-weekly-kpi-briefing.json)
3. Open the imported workflow

### 4. Create credentials

| Node | Credential | Notes |
|---|---|---|
| `Run KPI Query` | Postgres credential | Use a read-only role. Never reuse a write credential here. |
| `Slack Post Briefing` | Slack bot token | Needs `chat:write`. Set the channel in the node, then invite the bot to it. |
| `Email Send Briefing` | Gmail OAuth2 | Set the recipient in `sendTo`. |
| `Log Run to Sheets` | Google Sheets OAuth2 | Point it at a sheet with a `KPI Log` tab. |
| Optional AI commentary | OpenRouter API key | Add an HTTP Request node hitting `https://openrouter.ai/api/v1/chat/completions` |

### 5. Customize the queries

Open the **Define KPI Queries** node. It holds an array of `{label, sql}` objects. Replace the two sample entries with the queries that actually matter to you (revenue WoW, new signups today, top product, whatever). Aim for queries that return a single `value` column — the formatter assumes this.

### 6. Set the schedule

The trigger is pre-set to `0 6 * * 1` (Mondays at 06:00 in n8n's instance timezone). Change the cron in the **Every Monday 06:00** node, and confirm n8n's `TZ` env var matches the timezone you actually want — see [`docs/SETUP.md`](docs/SETUP.md).

### 7. Check the delivery branches and activate

Three branches already hang off **Format Briefing**, which emits `{ html, text }`. Set the
Slack channel, the email recipient, and the Sheet ID, and delete any branch you do not
want. Test once with **Execute Workflow**, then activate.

## Configuration

- **Different schedule**: edit the cron in `Every Monday 06:00`. Common variants: `0 9 * * 1-5` (weekdays 09:00), `0 8 * * *` (every day 08:00), `0 16 * * 5` (Friday wrap-up at 16:00).
- **Different SQL flavor**: swap the Postgres node for the MySQL, BigQuery, or Snowflake node. The Set/Split/Aggregate/Code nodes don't care which database returned the results.
- **Charts in the digest**: add a QuickChart HTTP node before the formatter and embed the returned image URL in the HTML. The pattern is borrowed from the deeper [Supabase Data Analyst Agent](https://github.com/MinaSaad1/n8n-supabase-data-analyst-agent) template.
- **AI commentary**: insert an HTTP Request node between `Aggregate Results` and `Format Briefing`. Pass the aggregated values into a Claude prompt that returns a two-sentence "what's interesting this week" line. Edit the formatter to render the commentary above the bullets.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Workflow runs but no message arrives | Delivery credentials not set | Open `Slack Post Briefing`, `Email Send Briefing` and `Log Run to Sheets` and confirm each has a credential and a real destination. |
| Postgres node errors with "permission denied" | Credential's role lacks SELECT on the queried table | Grant SELECT on the specific tables only. Don't use a superuser credential. |
| Cron fires at the wrong time | n8n's `TZ` env var is UTC | Set `TZ=Africa/Cairo` (or your zone) in your n8n instance. See [`docs/SETUP.md`](docs/SETUP.md). |
| `Format Briefing` returns "undefined" | KPI query returns a column other than `value` | Either alias your column with `SELECT my_metric AS value FROM ...` or edit the formatter to use the actual column name. |
| Slack delivery silently drops | Bot not invited to the channel | Re-invite your Slack bot to the target channel and confirm `chat:write` scope. |

## Security

Three things matter for this workflow:

1. **Database credential scope** — read-only role, table-level grants, no superuser.
2. **Schedule abuse** — if your queries are expensive, a misconfigured cron can hammer prod. Pre-aggregate into a materialized view if needed.
3. **Output destination secrecy** — the digest can contain revenue, churn, or PII. Send to private channels, not company-wide ones.

Full threat model and layered defenses in [`docs/SECURITY.md`](docs/SECURITY.md).

## Roadmap

- [ ] Optional QuickChart sub-workflow for embedded trendlines
- [ ] Week-over-week diff column in the formatter
- [ ] Threshold-based alerting (only ping when KPI breaches a number)
- [ ] Sub-workflow for Claude commentary so it's drop-in, not glued

## License

MIT — see [LICENSE](LICENSE).

## Credits

Built by [Mina Saad](https://github.com/MinaSaad1). Part of the [n8n-ai-agents catalog](https://github.com/MinaSaad1/n8n-ai-agents).

---

## Need this running in your business?

This template is free and MIT, and it is meant to be forked. Getting one into
production against your real data, your credentials and your edge cases is a
different job, and it is the one I do.

I work out what is actually costing a business, then build whatever fixes it: an
AI agent, an automation, or a full application. Handed over so your team owns it.

[Book a call](https://cal.com/minasaad/60min) · [mina-saad.com](https://www.mina-saad.com)
