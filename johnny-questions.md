# Johnny's Questions — Answered

## a. What GitHub repo(s) already exist from our previous work?

Three repos under [raustinholland-dot](https://github.com/raustinholland-dot):

1. **[COMPLETE-AGENTIC-WORKFLOW](https://github.com/raustinholland-dot/COMPLETE-AGENTIC-WORKFLOW)** — The main project repo. Contains the full n8n-based Deal Intelligence Engine: Docker Compose setup, n8n workflow JSONs, Postgres schema, Qdrant config, Deal Room UI, Python scripts (transcription, backfill, audit), and all Claude Code memory/command files. This is the most comprehensive source.

2. **[DEAL_PATH](https://github.com/raustinholland-dot/DEAL_PATH)** — Early prototype of the Deal Path scoring concept. Predates the full engine build.

3. **[n8n.echo](https://github.com/raustinholland-dot/n8n.echo)** — n8n workflow experiments from early development.

4. **[johnny-system](https://github.com/raustinholland-dot/johnny-system)** (this repo) — The knowledge transfer repo you're reading now. Organized and documented for Johnny's consumption.

---

## b. What's the full P2V2C2 scoring rubric?

### Six Dimensions (0-5 each, 30 max total)

**PAIN**
- 0 = No knowledge of pain
- 1 = PC (Potential Champion) has shared their situation
- 2 = PC has admitted a pain
- 3 = PC has indicated the pain of the PES (Potential Executive Sponsor)
- 4 = PES has admitted a pain
- 5 = ES (Executive Sponsor) has agreed pain is large enough to change

**POWER**
- 0 = No idea who is power
- 1 = Indication of a PES
- 2 = Champion agreed to take us to PES
- 3 = Met with PES (or senior leader effectively functioning as PES)
- 4 = ES has agreed to the DAP
- 5 = Steps of DAP are on schedule

**VISION**
- 0 = No idea of their needs
- 1 = Begun to define needs
- 2 = Mapped our capabilities to their needs
- 3 = They agreed to proof criteria (or described specific architecture/operational model)
- 4 = ES agreed to vision of improved future state
- 5 = ES is painting vision for others in org

**VALUE**
- 0 = Benefits unknown
- 1 = Believe situation is causing them pain (financial cost implied)
- 2 = Defined cost of their pain
- 3 = They believe our solution addresses pain
- 4 = ES shared ROI/benefits with DM
- 5 = DM (finance/UDM) agreed to financial terms

**CHANGE**
- 0 = No one committed to change
- 1 = PC is open to change
- 2 = PC confirmed PES will meet with us
- 3 = PES agreed they need to change
- 4 = ES chose Clearwater specifically OR external deadline creates real pressure to decide
- 5 = ES convinced UDM they must change

**CONTROL**
- 0 = Buying process unknown
- 1 = Champion described process
- 2 = Met with PES (first substantive exec meeting)
- 3 = Pain admitted + vision created for ES
- 4 = ES agreed to the DAP
- 5 = DAP is complete (all milestones executed)

### PE Sponsor Score (0-5)
- 0 = No PE/board/investor pressure identified
- 1 = PE/board pressure mentioned but not confirmed as driver
- 2 = PE/board pressure confirmed as driver of this specific initiative
- 3 = Austin met with PE/board-level contact on deal
- 4 = PE/board sponsor engaged directly in deal's progress
- 5 = PE/board sponsor actively driving deal alongside ES

### Critical Activity Stage (CAS) — Full Progression

**Discover:**
- 1A: Pre-qualify prospect (no meaningful contact)
- 1B: Identify Potential Champion (initial contact, finding someone with pain)
- 1C: Share IT Storyboard (sharing industry perspective to create urgency)
- 1D: Champion shares situation (actively sharing current state, pain points)

**Qualify:**
- 2A: Validate current State, Pain, Change (pain not fully validated)
- 2B: Set expectations for process (preparing Champion for PES meeting)
- 2C: Gain access to power/ES (meeting or working to meet budget authority)
- 2D: Define buying process + Prepare DAP (understanding procurement, timeline)
- 2VO: ES bought into DAP (formal agreement on milestones)

**Prove:**
- 3A: Determine Proof Criteria, Co-create (client describes successful solution)
- 3B: Document Approach (AD drafted, Validation Meeting scheduling)
- 3C: Validation Meeting — Present AD (seeking ES verbal agreement)
- 3D: Email AD w/ Pricing (formal pricing sent)
- 3VO: ES agreed to business proposal

**Negotiate:**
- 4A: Revise DAP w/steps to close
- 4B: Present MSA/SOW (formal contract documents)
- 4C: Exchange red-lines (legal/procurement review)
- 4D: Customer committed to sign date
- 4VO: Negotiations Complete (ready for signature)

**Close:**
- 5A: Both parties agree on terms
- 5VO: Contracts signed (deal closed-won)

**CAS Assignment:** Walk through every stage from 1A forward. The CAS is the FIRST stage NOT YET COMPLETED — what Austin needs to do next.

---

## c. What agent designs did we create?

Six fully designed agents plus supporting workflows:

### 1. The Receptionist (CW-01 — Ingestion Classifier)
- **Role:** Receives all incoming communications, classifies them, attributes to deals, chunks, embeds into Qdrant
- **Input:** Outlook emails via Power Automate webhook, voice memo transcripts
- **Output:** Classified + embedded documents in Qdrant, ingestion_log entry in Postgres
- **Interactions:** Triggers CW-02 (Analyst) after every successful ingestion. Routes low-confidence items to attribution queue for Austin's review.
- **Key logic:** 10 classification rules, domain blocklist, entity type detection (6 types), confidence routing, contextual enrichment headers on every chunk

### 2. The Analyst (CW-02 — P2V2C2 Scorer)
- **Role:** Scores every deal using the full P2V2C2 methodology via Claude Opus
- **Input:** deal_id + trigger_message_id from CW-01 or nightly schedule
- **Output:** 22 artifacts per scoring run → appended to deal_health table (never updated)
- **Interactions:** Triggered by CW-01. Triggers CW-05a (AD Tracker). Runs 15 RAG queries against Qdrant before scoring.
- **Key logic:** Full rubric enforcement, recency rule, behavioral evidence, proposal separation, CAS step-by-step assessment, DAP projection with business day rules, stakeholder role assignment, strategic next_step (not tactical), dry-wit internal team update

### 3. The Concierge (CW-04 — Chat Agent)
- **Role:** Austin's interactive assistant for deal questions, draft requests, pipeline analysis
- **Input:** Chat messages from Deal Room UI widget
- **Output:** Conversational responses, draft triggers
- **Interactions:** Calls CW-05 (Ghostwriter) for drafts. Has 7 tools: search_deal_rag, get_deal_health, search_pipeline, get_attribution_queue, generate_output, approve_output, search_internal_rag
- **Key logic:** Mandatory Think protocol, zero-fabrication rule, score change notification surfacing, deal-scoped RAG, formatting rules (no markdown headers, no emoji)

### 4. The Ghostwriter (CW-05 — Output Generation)
- **Role:** Writes in Austin's voice — emails, planners, updates, approach docs
- **Input:** deal_id + output_type + recipient + instructions from CW-04
- **Output:** JSON (subject, body, summary) → logged to outputs_log, sent via Gmail
- **Interactions:** Called by CW-04. Reads both outputs_log (own drafts) and ingestion_log (Austin's actual sent emails) for calibration.
- **Key logic:** 6 output types, output memory (never repeat), calibration loop (AI draft vs actual send), CPS terminology only in internal content

### 5. The Wise Elder (CW-09 — Nightly Sweep) — DRAFT, NOT DEPLOYED
- **Role:** Nightly pattern analysis across all deals. Detects behavioral shifts and time decay.
- **Input:** All active deals + scoring history + time since last activity
- **Output:** Sweep scores + deal narrative + re-engagement recommendations
- **Interactions:** Would trigger CW-05 for recommended outreach
- **Key logic:** Can only HOLD or DECREASE scores (never increase). Looks for subtle shifts: tone changes, forward-looking language disappearing, silence where there shouldn't be. "You are not here to be right. You are here to see clearly."

### 6. The Courier (CW-06 — Echo Sync) — DEACTIVATED
- **Role:** Push P2V2C2 scores to Salesforce opportunity fields
- **Input:** Scoring data from CW-02
- **Output:** Salesforce field updates (17 fields mapped)
- **Status:** Deactivated after CAS picklist validation bug. Will be replaced by direct Salesforce API.

### Supporting Workflows
- **CW-12 (Calendar Sync):** Processes calendar events, creates shell deals, tracks attendee responses
- **CW-16 (Alert Handler):** Pushover notifications (attribution alerts, errors, new deals, hourly digest)
- **CW-17 (Outbound Capture):** Captures Austin's sent emails for Ghostwriter calibration
- **CW-20 (Error Watchdog):** Self-healing error management, auto-triage, auto-remediation

---

## d. What's the current state of the Mission Control UI?

### Tech Stack
Single-page application in **vanilla HTML/CSS/JavaScript** — no React, no framework, no build step. One file: `index.html` (9,290 lines). Served via `file://` or simple HTTP server.

### What Works
- **Five-view architecture:** Global Pipeline | Detail | Internal | Knowledge | Log
- **Global Pipeline:** Sortable columns, quarter grouping, stage/quarter filters, Pipeline/Next Steps toggle. Filtered to opportunities only.
- **Detail View:** Left panel (P2V2C2 scores, sparkline, combined timeline, rolling bar graph), center chat widget, right panel (drafts, activity, DAP, trace)
- **Dark/Light mode:** Toggle in topbar, localStorage persistent
- **Chat integration:** Deal-scoped queries against n8n webhook backend
- **Draft editor:** Multi-draft nav, badge count, approve/dismiss/revise buttons, 30s auto-poll
- **Triage queue:** Attribution queue with assign/mark internal/trash actions
- **Deal drawer:** Active opportunities sorted by close date, pending deals hidden (search only)
- **Internal view:** Sub-tabs for Projects, Events, Tasks (filtered by entity type)
- **Knowledge view:** Standalone tab with sidebar, grid, add/edit/delete
- **Log view:** Type badges, Review Mode with numbered rows, deal picker
- **Canvas-rendered visualizations:** Sparkline card, combined timeline (4E), rolling bar graph

### Design System
- Font: Inter, 14px/1.55 base
- Accent: Indigo (#4f46e5)
- WCAG AA compliant contrast ratios
- Design tokens for colors, shadows, radii
- Favicon: Variant D compact database cylinder (3-section, stroke-only)

### What's Stubbed or Broken
- Review Mode # column may display incorrectly
- Beveled left edge in Chrome file:// (resolves with HTTP)
- Drafts disabled pending Ghostwriter calibration
- New Event/Task modals use `prompt()` instead of proper modals
- Backend depends on n8n webhooks (being retired)

---

## e. What n8n workflows were built or planned?

### Built and Deployed (8 workflows)

1. **CW-01 Ingestion** (74 nodes) — Gmail/Outlook → classify → chunk → embed → Qdrant + Postgres. Trigger: Power Automate webhook.
2. **CW-02 Deal Scorer** (34 nodes) — 15 RAG queries → Opus P2V2C2 scoring → 22 artifacts → Postgres. Trigger: webhook from CW-01 or nightly schedule.
3. **CW-04 Chat Agent** (24 nodes) — AI Agent with 7 tools, Think protocol, deal-scoped RAG. Trigger: n8n chat widget.
4. **CW-05 Ghostwriter** (15 nodes) — Output generation in Austin's voice, 6 output types, output memory. Trigger: webhook from CW-04.
5. **CW-12 Calendar Sync** (21 nodes) — Calendar events → parse attendees → upsert deals → Postgres. Trigger: Power Automate webhook.
6. **CW-16 Alert Handler** — Pushover push notifications for various event types.
7. **CW-17 Outbound Capture** — Austin's sent emails captured for Ghostwriter calibration. Trigger: Power Automate webhook.
8. **CW-20 Error Watchdog** (14 nodes) — Self-healing error management, auto-triage, runs every 5 minutes.

### Built but Deactivated
- **CW-06 Echo Sync** (7 nodes) — Salesforce push. Deactivated due to picklist validation bug.

### Planned but Not Built
- **CW-09 Wise Elder** — Nightly sweep agent. Full prompt designed, not yet deployed as workflow.
- **CW-07 Salesforce Sync** (Phase 6) — Bi-directional Salesforce sync via direct API (not Make.com). Requirements written, not built.

All workflow JSON files are exported in the `workflows/` directory. The prompts extracted from them are in `agent-designs/`.

---

## f. What were the biggest lessons learned from approaches that didn't work?

### 1. Webhook chains are fragile
The system depended on: Power Automate → ngrok → n8n webhook → n8n webhook → n8n webhook → Make.com webhook. Any link dying silently broke the pipeline. Austin would go days without knowing ingestion had stopped.

### 2. Don't use MCP to write workflows
The n8n MCP server corrupted toolWorkflow nodes when used for partial updates (dropped `source` and `workflowId` fields). MCP was permanently disabled. Deploy loop only.

### 3. LangChain sub-nodes crash
`documentDefaultDataLoader` crashes in n8n 2.9.4. Replaced with direct HTTP API calls for all Qdrant operations. Framework abstractions hide failures.

### 4. "Be conservative" kills scoring
Early prompts told the Analyst to be conservative. This depressed all scores uniformly, making the system useless. Fix: calibrate for accuracy, not safety.

### 5. Clearwater proposals ≠ prospect agreement
Scoring Austin's own proposals as "prospect agreed to value/vision" inflated scores. Fix: tag proposals as `clearwater_proposal` and instruct the Analyst to only score agreement from prospect's own words.

### 6. Make.com + Salesforce = data destruction
CW-06 pushed raw Postgres scores without validating CAS picklist values. 120+ retries, then overwrote Austin's manual SF corrections right before a meeting. Make.com permanently retired.

### 7. Escape characters break silently
`!==` → `\!==` in zsh/Python heredocs. Workflows activate fine but every execution fails with no clear error. Fix: json.load/dump roundtrip for JS code.

### 8. Complex infrastructure ≠ reliable infrastructure
Docker + n8n + Qdrant + Postgres + Redis + PA + ngrok + Make.com + Gmail OAuth = something was always broken. Austin switched to Gemini gems because they just worked. This is why OpenClaw exists.

### 9. Redis poisons sessions
Bad formatting from old prompts gets cached in Redis chat memory. Even after fixing prompts, old sessions produce malformed output. Must flush Redis after prompt changes.

### 10. Gmail trigger version matters
n8n Gmail trigger typeVersion must stay at 1 (1.3 breaks it). Node IDs must be UUIDs, not slugs.

---

## g. Is there a Deal Path system prompt that made the Gemini Gem work well?

I don't have direct access to the Gemini Gem's system prompt — it lives inside Google AI Studio, not in the project codebase. However, the CW-04 Concierge system prompt (see `agent-designs/cw04-concierge.md`) and the CW-02 Analyst prompt (see `agent-designs/cw02-analyst.md`) are the most refined versions of the Deal Path intelligence that we developed. These were iterated extensively through production use with ~25 active deals and represent the most complete expression of the P2V2C2 scoring and deal intelligence methodology.

The key elements that made the system work well when it was working:
- **The Think protocol** — forcing the agent to plan before acting
- **Zero-fabrication rule** — must call a tool before answering anything about deals
- **Formatting rules** — no markdown headers, no emoji, clean prose
- **Lead with recency** — Austin wants to know what's happening NOW, not full history
- **Strategic next steps** — "what do we need to accomplish" not "what email to send"
- **CPS terminology** — speaking Austin's language (Champion, PES, ES, DAP, CAS)

Austin: if you want the Gemini Gem's exact prompt text transferred, you'll need to copy it from Google AI Studio and add it to this repo. I can help format it.
