# Workflow Architecture

These are n8n workflow exports (JSON). They represent the automation pipelines that powered the Clearwater Deal Intelligence Engine. While n8n is being retired in favor of OpenClaw, the logic and prompts inside these workflows are the intellectual foundation.

## Workflow Chain

```
Outlook Email → Power Automate webhook
  → CW-01 (Ingestion): classify → dedupe → chunk → embed → Qdrant + Postgres
      ↓ POST /webhook/deal-health-trigger
  → CW-02 (Deal Scorer): 15 RAG queries → Opus scores 22 artifacts → Postgres
      ↓ POST /webhook/ad-tracker-trigger
  → CW-05a (AD Tracker): gap assessment + approach doc tracking

Chat Widget
  → CW-04 (Chat Agent): 7 tools, Think protocol, deal-scoped RAG
      ↓ POST /webhook/output-request
  → CW-05 (Ghostwriter): RAG + output history → Claude generates → Gmail send

Calendar (Power Automate)
  → CW-12 (Calendar Sync): parse attendees → upsert deal → Postgres
      ↓ POST /webhook/deal-health-trigger
  → CW-02 (zero-score placeholder for shell deals)
```

## Workflow Registry

| ID | Name | File | Nodes | Status |
|---|---|---|---|---|
| `G6kZgyHCK0qHNhRj` | CW-01 Ingestion | workflow-01-ingestion.json | 74 | Active |
| `oOnzLBeQzu5M7nc4` | CW-02 Deal Scorer | workflow-02-deal-health.json | 34 | Active |
| `K2i48dUP1MgYXQzA` | CW-05 Ghostwriter | workflow-03-output-gen.json | 15 | Active (drafts disabled) |
| `TBHuUQFya252wZXL` | CW-06 Echo Sync | workflow-06-echo-sync.json | 7 | DEACTIVATED |
| `ZT0b4KVNggCp7XjX` | CW-12 Calendar Sync | workflow-12-calendar-sync.json | 21 | Active |
| `8ygX3a6Qr6fTsG8K` | CW-16 Alert Handler | workflow-16-alert-handler.json | — | Active |
| — | CW-17 Outbound Capture | workflow-17-outbound-ingestion.json | — | Active |
| `piaR6UWqXyzSedLa` | CW-20 Error Watchdog | workflow-20-watchdog.json | 14 | Active |

## What Matters for Johnny

The workflow JSON files are n8n-specific and won't run outside n8n. But the **prompts inside them** are the real value:

- **CW-01:** Classification prompt with 10 rules → see [agent-designs/cw01-receptionist.md](../agent-designs/cw01-receptionist.md)
- **CW-02:** Full Analyst scoring prompt + rubric → see [agent-designs/cw02-analyst.md](../agent-designs/cw02-analyst.md)
- **CW-04:** Chat agent system prompt + Think protocol → see [agent-designs/cw04-concierge.md](../agent-designs/cw04-concierge.md)
- **CW-05:** Ghostwriter output prompt + types → see [agent-designs/cw05-ghostwriter.md](../agent-designs/cw05-ghostwriter.md)
