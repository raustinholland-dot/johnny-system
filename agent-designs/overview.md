# Agent Architecture — The Office Analogy

The Clearwater Deal Intelligence Engine uses an "office" metaphor. Each agent is a person with a specific role, working autonomously but passing work to each other via triggers.

## The Agents

### The Receptionist (CW-01 Ingestion)
**Role:** Front desk. Receives every incoming communication (emails, transcripts, PDFs, PowerPoints, CSVs, calendar invites), opens the envelope, figures out which deal it belongs to, files it in the right cabinet (Qdrant namespace), and logs it in the registry (Postgres ingestion_log).

**Input:** Outlook emails via Power Automate webhook, voice memo transcripts via CLI
**Output:** Classified, chunked, embedded documents in Qdrant + ingestion_log entry
**Triggers:** CW-02 (The Analyst) after every successful ingestion

### The Analyst (CW-02 Deal Scorer)
**Role:** The senior analyst who scores every deal using P2V2C2. Reads all evidence via RAG (15 targeted queries against Qdrant), then produces 22 artifacts including 6 dimension scores, CAS, DAP, stakeholder map, risks, next step, and an internal team update written with dry wit.

**Input:** deal_id + trigger_message_id from CW-01 or nightly schedule
**Output:** Full deal_health row (60+ columns) appended to Postgres
**Triggers:** CW-05a (AD Tracker) for approach document gap assessment

### The Concierge (CW-04 Chat Agent)
**Role:** Austin's assistant. Answers deal questions, generates drafts, surfaces notifications, checks attribution queue. Has 7 tools and a mandatory Think protocol. Never fabricates — always calls a tool first.

**Input:** Chat messages from n8n chat widget in Deal Room UI
**Output:** Conversational responses, draft generation triggers
**Triggers:** CW-05 (Ghostwriter) for draft generation via webhook

### The Ghostwriter (CW-05 Output Generation)
**Role:** Writes in Austin's voice. Generates follow-up emails, pre-call planners, internal team updates, circle-back emails, meeting confirmations, and approach document content. Always checks output history first so it never repeats prior communications to the same recipient.

**Input:** deal_id + output_type + recipient info + instructions from CW-04
**Output:** JSON with subject, body, content_summary → logged to outputs_log
**Delivery:** Gmail send to Austin's Outlook

### The Courier (CW-06 Echo Sync) — DEACTIVATED
**Role:** Pushes P2V2C2 scores to Salesforce. Deactivated 2026-03-11 after CAS picklist validation bug overwrote Austin's manual SF data with raw Postgres scores.

**Input:** Scoring data from CW-02
**Output:** Salesforce opportunity field updates
**Status:** Will be replaced by direct Salesforce API calls (no Make.com)

### The Receptionist's Calendar Desk (CW-12 Calendar Sync)
**Role:** Processes calendar invites from Power Automate. Creates shell deals for new external domains. Tracks attendee responses and external/internal classification.

**Input:** Calendar events via Power Automate webhook
**Output:** calendar_events table entries + new deal records
**Triggers:** CW-02 (calendar-only zero-score placeholder for shell deals)

### The Wise Elder (CW-09 Sweep) — NOT YET DEPLOYED
**Role:** Nightly pattern analysis. Looks at deals through the lens of silence, behavioral shifts, and time decay. Can hold or decrease scores but never increase them (only new evidence can do that). Sees what the Analyst can't — the subtle signs of a deal quietly dying.

**Input:** All active deals + their full scoring history + time since last activity
**Output:** Sweep scores + deal narrative + re-engagement recommendations
**Philosophy:** "You are not here to be right. You are here to see clearly."

### The Alert Handler (CW-16)
**Role:** Sends Pushover notifications for attribution alerts, critical errors, new deals, and hourly digests.

### The Outbound Watcher (CW-17)
**Role:** Captures Austin's sent emails from Outlook via Power Automate. Feeds the Ghostwriter's calibration loop — comparing AI drafts to what Austin actually sent.

### The Error Watchdog (CW-20)
**Role:** Self-healing error management. Polls every 5 minutes, auto-triages known noise patterns (orphaned webhooks, PA duplicate crashes), auto-acknowledges noise in workflow_errors table, auto-deletes crashed executions. Only novel/unknown errors trigger Pushover alerts.

## Interaction Chain

```
Outlook Email → Power Automate → CW-01 (classify + embed)
                                    ↓
                                 CW-02 (score P2V2C2)
                                    ↓
                                 CW-05a (AD Tracker)

Chat Widget → CW-04 (answer + think)
                 ↓ (if draft requested)
              CW-05 (generate output)
                 ↓
              Gmail → Austin's Outlook

Calendar → Power Automate → CW-12 (sync events)
                               ↓
                            CW-02 (zero-score placeholder)

Nightly → CW-09 Wise Elder (sweep all deals) [planned]
```

## Orchestration Model
Claude Code is the **orchestrator only**. It never does heavy lifting directly — it launches sub-agents for parallel execution, monitors progress, and reports results. The deploy loop for workflow changes: sub-agent writes JSON → push-workflow.sh → verify execution.
