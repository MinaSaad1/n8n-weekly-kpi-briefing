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
        ├──▶ Slack Post Briefing
        ├──▶ Email Send Briefing
        └──▶ Log Run to Sheets
```

The digest fans out to three delivery branches in parallel. Each one is independent, so
deleting the two you do not want leaves a working workflow.

## Components

### Schedule Trigger (`Every Monday 06:00`)

Cron-based. Default: `0 6 * * 1` (Mondays at 06:00 in n8n's instance timezone). The schedule decides everything downstream. When in doubt, set the cron more conservatively (mornings, weekdays only) to avoid duplicate runs during deploys or restarts.

The trigger fires in n8n's instance timezone, not the workflow's. If your n8n container runs in UTC, "06:00" is UTC. Set the `TZ` environment variable on the n8n instance to match the wall-clock time you actually want.

### Define KPI Queries (`Set` node)

Holds the entire KPI specification as a single array of `{label, sql}` objects. This is the only place users edit when they want to change what's reported, with no node-by-node surgery.

The data shape is intentional: `label` is what the reader sees, `sql` is the query, and the column it returns is conventionally aliased to `value`. The formatter expects that convention.

### Split KPIs (`splitOut`)

Fans the array out to one item per KPI so each query runs independently. This gives you per-query failure isolation: a single bad query won't abort the whole digest, n8n surfaces it in the executions panel and the rest of the digest still renders.

### Run KPI Query (`Postgres` node)

`executeQuery` mode, expression-bound to `{{ $json.sql }}` from the upstream Set node. The Postgres credential is shared across every iteration: one credential, many queries.

The node is generic enough that swapping to MySQL, BigQuery, or Snowflake is a node-type swap with no other workflow changes. The Set/Split/Aggregate/Code chain is database-agnostic.

### Aggregate Results (`aggregate`)

Recombines the per-query outputs into a single item with all rows under one field. Without this step, each KPI would render as a separate digest. Aggregate is what turns "N parallel results" into "one digest."

### Format Briefing (`Code` node)

Builds two parallel representations of the digest:

- `html`: for email recipients (HTML headings + bulleted list)
- `text`: for Slack/Notion (plain text bullets)

Producing both up front means each delivery branch picks the field it wants: Slack takes `text`, email takes `html`. This is the same pattern used in the deeper data-analyst agents in the catalog.

## Design decisions worth calling out

### Why a Set node holds the KPI spec instead of database-driven config

A Set node is editable in the n8n UI without touching the database. For a workflow this size, the configuration is the workflow. There's no point introducing a config table you have to maintain separately. If your KPI list grows past ~20 entries, then yes, externalize it.

### Why Code over Function for the formatter

The Code node returns `[{json: ...}]`, which slots cleanly into n8n's downstream expression syntax. Function nodes would also work; Code is the modern pattern.

### Why delivery is now included

This template used to stop at `Format Briefing` and leave delivery to you, on the theory
that "where the digest lands" is too user-specific to bake in. In practice that meant
nobody could import it and see it work, which made it the hardest template in the
catalog to evaluate. It now ships with all three common destinations wired in parallel.
Deleting a branch takes one keystroke; building one from scratch did not.

### Why it runs Mondays and not every weekday

The digest is a start-of-week orientation, not a daily pulse. A Monday 06:00 run lands
before anyone opens the dashboard and sets the agenda for the week. Change the cron to
`0 9 * * 1-5` in the trigger if your team prefers a daily rhythm; nothing downstream
cares how often it fires.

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
- Consider adding a `Log to Sheet` or `Log to Postgres` step at the end to keep a history of digest runs, which is useful for "did Tuesday's digest go out?" without trawling the executions panel.

## See also

- [SECURITY.md](SECURITY.md): threat model, layered defenses, what to lock down before production
- [SETUP.md](SETUP.md): Postgres role setup, timezone configuration, KPI query patterns
- [Catalog architecture principles](https://github.com/MinaSaad1/n8n-ai-agents/blob/main/docs/architecture-principles.md): patterns shared across every template in the collection
