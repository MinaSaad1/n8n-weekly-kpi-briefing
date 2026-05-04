# Architecture

## High-level

```
Schedule Trigger (cron)
        │
        ▼
Set node ─── KPI definitions: array of {label, sql}
        │
        ▼
Split Out ─── one item per KPI
        │
        ▼
Postgres executeQuery ─── runs each SQL, returns rows
        │
        ▼
Aggregate ─── recombines all KPI outputs into one item
        │
        ▼
Code node ─── formats {html, text} digest
        │
        ▼
( your delivery node — Slack / Email / Notion / etc. )
```

The workflow is intentionally a starter you finish. The delivery node is excluded so you wire it to whatever channel you actually use, and so the template stays portable across Slack/email/Teams/Notion variants without forcing one stack.

## Components

### Schedule Trigger (`Every Weekday 9am`)

Cron-based. Default: `0 9 * * 1-5` (weekdays at 09:00 in n8n's instance timezone). The schedule decides everything downstream — when in doubt, set the cron more conservatively (mornings, weekdays only) to avoid duplicate runs during deploys or restarts.

The trigger fires in n8n's instance timezone, not the workflow's. If your n8n container runs in UTC, "09:00" is UTC. Set the `TZ` environment variable on the n8n instance to match the wall-clock time you actually want.

### Define KPI Queries (`Set` node)

Holds the entire KPI specification as a single array of `{label, sql}` objects. This is the only place users edit when they want to change what's reported — no node-by-node surgery.

The data shape is intentional: `label` is what the reader sees, `sql` is the query, and the column it returns is conventionally aliased to `value`. The formatter expects that convention.

### Split KPIs (`splitOut`)

Fans the array out to one item per KPI so each query runs independently. This gives you per-query failure isolation: a single bad query won't abort the whole digest, n8n surfaces it in the executions panel and the rest of the digest still renders.

### Run KPI Query (`Postgres` node)

`executeQuery` mode, expression-bound to `{{ $json.sql }}` from the upstream Set node. The Postgres credential is shared across every iteration — one credential, many queries.

The node is generic enough that swapping to MySQL, BigQuery, or Snowflake is a node-type swap with no other workflow changes. The Set/Split/Aggregate/Code chain is database-agnostic.

### Aggregate Results (`aggregate`)

Recombines the per-query outputs into a single item with all rows under one field. Without this step, each KPI would render as a separate digest. Aggregate is what turns "N parallel results" into "one digest."

### Format Briefing (`Code` node)

Builds two parallel representations of the digest:

- `html` — for email recipients (HTML headings + bulleted list)
- `text` — for Slack/Notion (plain text bullets)

Producing both up front means the delivery node downstream doesn't have to format anything — it just picks the field it wants. This is the same pattern used in the deeper data-analyst agents in the catalog.

## Design decisions worth calling out

### Why a Set node holds the KPI spec instead of database-driven config

A Set node is editable in the n8n UI without touching the database. For a workflow this size, the configuration is the workflow — there's no point introducing a config table you have to maintain separately. If your KPI list grows past ~20 entries, then yes, externalize it.

### Why Code over Function for the formatter

The Code node returns `[{json: ...}]`, which slots cleanly into n8n's downstream expression syntax. Function nodes would also work; Code is the modern pattern.

### Why the delivery node is excluded

The other 9 templates in this playbook bake delivery into the workflow. This one doesn't — the assumption is that "where the digest lands" is the most user-specific decision, and forcing Slack-or-email at template level either alienates users on Notion/Teams or forces them to delete two nodes before they can use it. Better to let users plug their own.

### Why it runs weekdays and not just Mondays

A Monday-only digest is a lot of data to absorb after the weekend. Weekday-daily digests stay smaller, more recent, and more actionable. Change the cron to `0 6 * * 1` if your team prefers the Monday wrap-up rhythm.

## Performance notes

| Step | Latency expectation |
|---|---|
| Schedule fire | Instant |
| Define KPI Queries | <50 ms |
| Split + iterate | <100 ms per KPI dispatch |
| Postgres executeQuery | Whatever your queries take. 10 KPIs × 500 ms = 5 sec total |
| Aggregate | <100 ms |
| Format Briefing | <100 ms |

If your queries take long enough to risk the n8n HTTP timeout (5 min default), pre-aggregate the numbers into a materialized view and have the workflow read from that.

## Observability

- **n8n Executions panel** is the primary debugging surface. Each scheduled run shows up there with green/red on every node.
- The **sticky note inside the workflow** carries the live README. Edit it as you customize so future-you knows what's wired where.
- Consider adding a `Log to Sheet` or `Log to Postgres` step at the end to keep a history of digest runs — useful for "did Tuesday's digest go out?" without trawling the executions panel.

## See also

- [SECURITY.md](SECURITY.md) — threat model, layered defenses, what to lock down before production
- [SETUP.md](SETUP.md) — Postgres role setup, timezone configuration, KPI query patterns
- [Catalog architecture principles](https://github.com/MinaSaad1/n8n-ai-agents/blob/main/docs/architecture-principles.md) — patterns shared across every template in the collection
