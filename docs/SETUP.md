# Setup notes

Specifics that don't fit cleanly in the README's Quickstart. Read this before activating in production.

## Postgres role setup

Create a dedicated role for this workflow. SELECT-only, scoped to the tables your KPIs actually query.

```sql
-- Run as a Postgres superuser on your warehouse
CREATE ROLE n8n_kpi_briefing LOGIN PASSWORD 'set-a-real-secret-here';

GRANT CONNECT ON DATABASE your_db TO n8n_kpi_briefing;
GRANT USAGE ON SCHEMA public TO n8n_kpi_briefing;

-- Grant SELECT only on the specific tables the KPI queries touch
GRANT SELECT ON public.orders TO n8n_kpi_briefing;
GRANT SELECT ON public.customers TO n8n_kpi_briefing;
GRANT SELECT ON public.subscriptions TO n8n_kpi_briefing;

-- If you use materialized views (recommended for expensive queries):
GRANT SELECT ON public.mv_kpi_digest TO n8n_kpi_briefing;
```

Then in n8n: **Credentials** → **New** → Postgres → fill in host, port, database, user `n8n_kpi_briefing`, the password, and SSL settings appropriate for your warehouse.

Bind this credential to the **Run KPI Query** node. Do not reuse a credential that has write or admin grants — the workflow doesn't need them and a leaked credential should not double as a foothold.

## Timezone configuration

The Schedule Trigger fires in n8n's instance timezone, not the workflow's. If your container is UTC and your cron says `0 6 * * 1`, you get 06:00 UTC, not 06:00 local.

To fix this for the whole n8n instance:

```bash
# In your docker-compose.yml or wherever you run n8n
environment:
  - TZ=Africa/Cairo            # or America/New_York, Europe/London, etc.
  - GENERIC_TIMEZONE=Africa/Cairo
```

Restart n8n. Confirm the schedule's "next run" time in the UI now matches your wall clock.

If you can't change the instance timezone (shared n8n, multi-team), express the cron in UTC offset. For Cairo (UTC+3, no DST since 2014), `0 9 * * 1-5` local is `0 6 * * 1-5` UTC.

## KPI query patterns

The included sample queries are placeholders. Replace them with your own using these patterns:

### Single scalar value

```sql
SELECT COUNT(*) AS value FROM public.orders WHERE created_at >= NOW() - INTERVAL '7 days';
```

### Sum or aggregate

```sql
SELECT SUM(total_amount) AS value FROM public.orders WHERE status = 'completed' AND created_at::date = CURRENT_DATE - 1;
```

### Comparison (this week vs last week)

```sql
SELECT
  COUNT(*) FILTER (WHERE created_at >= NOW() - INTERVAL '7 days') AS this_week,
  COUNT(*) FILTER (WHERE created_at >= NOW() - INTERVAL '14 days' AND created_at < NOW() - INTERVAL '7 days') AS last_week
FROM public.orders;
```

If you return more than one column, the formatter expects you to either alias one of them as `value` or edit `Format Briefing` to render the additional fields.

### Top N

```sql
SELECT product_name AS label, SUM(total_amount) AS value
FROM public.orders
WHERE created_at >= NOW() - INTERVAL '7 days'
GROUP BY product_name
ORDER BY value DESC
LIMIT 5;
```

This returns multiple rows, which the current formatter treats as multiple bullets under one KPI. If that's not what you want, run it as separate KPI entries (one per top product).

## Pre-aggregation pattern (recommended for expensive queries)

If any KPI query takes more than a couple of seconds, materialize it instead of computing it live:

```sql
CREATE MATERIALIZED VIEW public.mv_kpi_digest AS
SELECT
  'revenue_7d' AS metric,
  SUM(total_amount) AS value
FROM public.orders
WHERE status = 'completed' AND created_at >= NOW() - INTERVAL '7 days'

UNION ALL

SELECT
  'orders_7d',
  COUNT(*)::numeric
FROM public.orders
WHERE created_at >= NOW() - INTERVAL '7 days';

-- Refresh nightly via pg_cron, scheduled task, or a separate n8n workflow
REFRESH MATERIALIZED VIEW public.mv_kpi_digest;
```

The KPI workflow then reads from `mv_kpi_digest` with a fast SELECT instead of recomputing the aggregates on every run.

## Configuring the delivery nodes

The template ships with Slack, Gmail and Google Sheets already wired to `Format Briefing`.
Each needs a credential and a destination before it will run. Delete any branch you do
not want. The settings below are what each node expects.

### Slack

Open the **Slack Post Briefing** node. Set:

- **Resource**: Message
- **Operation**: Send
- **Channel**: your private channel (start with a test channel)
- **Text**: `={{ $json.text }}`

For richer formatting, use the **Blocks** field with Slack's Block Kit JSON.

### Email (Gmail / SMTP / Resend)

Open the **Email Send Briefing** node. Set:

- **To**: your address
- **Subject**: `KPI digest — {{ $now.format('YYYY-MM-DD') }}`
- **HTML body**: `={{ $json.html }}`
- **Text fallback**: `={{ $json.text }}`

### Notion

Add a **Notion** node (Append Block to Page). Useful if you want a running log of digests instead of throwaway messages.

## Optional: AI commentary

Insert an **HTTP Request** node between `Aggregate Results` and `Format Briefing`:

- **Method**: POST
- **URL**: `https://openrouter.ai/api/v1/chat/completions`
- **Auth**: Bearer token (your OpenRouter key)
- **Body** (JSON): a prompt that takes the aggregated KPI values and returns a 2-sentence "what's interesting" line

Then update `Format Briefing` to render the commentary above the bullet list.

Cost: roughly 1 USD/month for daily runs on Claude Sonnet via OpenRouter. Not worth it unless the trends are non-obvious.
