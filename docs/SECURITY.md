# Security & Hardening

## Threat model

What we assume:
- The n8n instance itself is reasonably hardened (auth on the UI, HTTPS, credentials stored encrypted at rest)
- The Postgres credential is held in n8n's credential store, not in the workflow JSON
- The delivery destination (Slack channel, email inbox) is access-controlled

What we don't protect against:
- A compromised n8n instance — once an attacker has admin on n8n, they own every workflow and credential
- Insider exfiltration via the digest output (someone with read on the Slack channel can read the numbers)
- Query injection through the `Define KPI Queries` node — the SQL is template-defined by the operator, not user input, so injection isn't in scope. **Do not** wire upstream user input into this node.

## Layered defenses (ordered by impact)

### Layer 1 — Database role scope

**Problem**: A workflow that reads with a write-capable credential is one bug away from corrupting your warehouse.

**Fix**: Create a Postgres role specifically for this workflow. Grant `SELECT` only, on only the tables it needs. Example:

```sql
CREATE ROLE n8n_kpi_briefing LOGIN PASSWORD 'use-a-real-secret';
GRANT CONNECT ON DATABASE your_db TO n8n_kpi_briefing;
GRANT USAGE ON SCHEMA public TO n8n_kpi_briefing;
GRANT SELECT ON public.orders, public.customers, public.subscriptions TO n8n_kpi_briefing;
```

Bind that role to the n8n credential. If a query tries to write, it errors out at the database, not at the n8n layer.

**Caveat**: If you swap in new tables for new KPIs, you have to grant SELECT on them too. This is the friction that keeps the role scoped.

### Layer 2 — Output destination secrecy

**Problem**: The digest can contain revenue, churn, headcount, customer counts, or other figures you don't want company-wide.

**Fix**: Send to a private Slack channel, a personal email inbox, or a Notion page with explicit access control. Never the `#general` channel. Audit the channel members list periodically.

**Caveat**: Slack channels look private but anyone with workspace admin can read them. For sensitive figures, use email-to-self or a dedicated leadership channel.

### Layer 3 — Schedule abuse and query cost

**Problem**: A misconfigured cron (`* * * * *` instead of `0 9 * * 1-5`) hammers your database every minute. Same risk if the workflow accidentally activates twice during a deploy.

**Fix**: Pre-aggregate expensive numbers into a materialized view and refresh once per day. The workflow reads the view, not the source tables. Even a misconfigured cron then has bounded cost.

**Caveat**: Materialized views drift from real-time. If your KPIs need to-the-minute accuracy, this isn't the right pattern — but for a weekly/daily briefing, drift is a feature, not a bug.

### Layer 4 — Credential rotation

**Problem**: Database passwords leak through screenshots, exported workflows, or terminated employees.

**Fix**: Rotate the workflow's Postgres password on a schedule (90 days is fine for read-only). Never export the workflow JSON with credentials embedded — n8n's export is supposed to strip them, but verify before sharing.

**Caveat**: Rotation breaks the workflow until the new password is updated in n8n's credential store. Do it during a quiet hour, not before Monday morning.

### Layer 5 — Audit logging of digest runs

**Problem**: A failed run goes unnoticed. Three weeks later someone asks why the digest stopped, and the executions panel only retains 30 days.

**Fix**: Add a final step that writes one row per run to a `kpi_digest_runs` table or a Google Sheet — timestamp, KPI count, success/error. This becomes your audit trail and makes failures investigable.

**Caveat**: Adding write capability anywhere in the flow means the role needs INSERT on that one table. Keep the grant tight.

## Priority if implementing only some

If you can only do a few:

1. ✅ **Database role scope** — non-negotiable. SELECT-only, table-level grants. Do this before activating.
2. ✅ **Output destination secrecy** — confirm the Slack channel or email inbox isn't broader than the data warrants.
3. ⬜ **Schedule sanity check** — read the cron one more time before clicking activate.
4. ⬜ **Audit logging** — add when you've been bitten by silent failure once.
5. ⬜ **Credential rotation** — schedule for the future.

## What about embedding the digest in a public dashboard?

Don't. The whole point of running it as a scheduled workflow is to push the digest to known recipients. If you want a public dashboard, build a separate read-only BI surface — don't repurpose the digest pipeline.

## What about adding AI commentary?

If you wire in a Claude/OpenRouter call (see Configuration in the README), the LLM sees your raw KPI numbers. That's fine for a self-hosted internal use case. It's not fine if your KPIs include PII, contractually-confidential figures, or anything subject to data residency rules. Audit what you're sending before activating.

## Reporting security issues

If you find a vulnerability in this template (not a misuse, an actual flaw), please open a [GitHub security advisory](https://github.com/MinaSaad1/n8n-weekly-kpi-briefing/security/advisories/new). Don't open a public issue.
