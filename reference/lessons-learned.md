# Lessons Learned — What Worked, What Broke, What to Avoid

## What Worked Well

### Agent Persona Model
The office analogy (Receptionist, Analyst, Concierge, Ghostwriter, Wise Elder) was an effective way to define clear responsibilities and avoid scope creep between agents. Each agent has a single job, clear inputs/outputs, and known triggers.

### P2V2C2 Scoring Framework
The scoring rubric, once properly calibrated, produced accurate deal assessments. Key breakthroughs:
- Behavioral evidence counting (not just explicit statements)
- Urgency as Change evidence
- Separating Clearwater proposals from prospect agreement
- The Analyst's dry-wit internal team updates were genuinely useful

### Output Memory Loop
The Ghostwriter seeing both its own drafts AND Austin's actual sent emails was the right design. The delta between proposed and actual is the calibration signal.

### Contextual Enrichment
Prepending `[DEAL CONTEXT]` headers to every chunk before embedding dramatically improved RAG retrieval precision. This is the Anthropic Contextual Retrieval pattern.

### Append-Only Scoring History
Never updating `deal_health` rows — always inserting new ones — preserved the full audit trail for trend analysis. Essential for the Wise Elder's time-decay assessment.

### Entity Type Classification
Expanding beyond just "deals" to 6 entity types (slug, opportunity, project, event, task, knowledge_base) was the right abstraction. Not everything is a deal.

### Think Protocol
Forcing the Chat Agent to Think before acting (plan tools, evaluate evidence, verify parameters) dramatically improved response quality.

## What Broke / What to Avoid

### n8n + Webhook Architecture = Fragile
The entire system depended on webhooks between workflows, Power Automate triggers, and ngrok tunnels. Any single point of failure (ngrok dying, Docker restarting, PA token expiring) silently broke the pipeline. Austin would go days without knowing ingestion had stopped.

**Lesson:** Don't build critical infrastructure on a chain of webhooks. Each link is a failure point.

### MCP for Workflow Authoring = Corrupts Data
Using the n8n MCP server to modify workflows corrupted toolWorkflow nodes by dropping source and workflowId fields. We disabled MCP permanently and switched to a deploy loop (curl → JSON → push-workflow.sh).

**Lesson:** Don't use MCP for write operations on complex JSON structures.

### LangChain Sub-Nodes in n8n = Broken
The `documentDefaultDataLoader` crashes in n8n 2.9.4. We replaced all LangChain Qdrant operations with direct HTTP API calls (chunk → embed → upsert).

**Lesson:** Use direct API calls for critical data operations. Framework abstractions hide failures.

### Make.com Webhooks → Salesforce = Data Destruction
The Courier (CW-06) pushed raw Postgres scores to Salesforce without validating CAS picklist values. A restricted picklist rejection triggered 120+ Make.com retries, then the raw data overwrote Austin's manual Salesforce corrections right before a meeting.

**Lesson:** Always validate output data against target system constraints. Never auto-push without validation. Make.com was permanently retired.

### Escape Character Bugs in Deploy Loop
`!==` becomes `\!==` and `!body` becomes `\!body` when zsh or Python heredocs escape `!`. This breaks n8n Code nodes silently — workflow activates but every execution fails with no clear error.

**Lesson:** Use `json.load`/`json.dump` roundtrip for JS code injection. ALWAYS check for `\!` in deployed code after push.

### Redis Chat Memory Poisoning
Bad formatting patterns get cached in Redis session memory. Even after fixing prompts, old sessions continue producing malformed output.

**Lesson:** Flush Redis after any system prompt changes: `docker exec clearwater-redis redis-cli -a $PASSWORD FLUSHDB`

### Scoring Conservatism Kills Value
Early prompts told the Analyst to "be conservative." This universally depressed scores and made the system useless for deal management — every deal looked the same.

**Lesson:** Calibrate for accuracy, not safety. If evidence supports a score, give it.

### Complex Infrastructure ≠ Reliable Infrastructure
Docker + n8n + Qdrant + Postgres + Redis + Power Automate + ngrok + Make.com + Gmail OAuth = a system where something was always broken. Austin started using Gemini gems instead because they just worked.

**Lesson:** Reliability > features. A simpler system that works every time beats a sophisticated system that breaks constantly. This is why OpenClaw (browser-based, single machine, no webhooks) is the replacement.

## What Should Carry Forward to Johnny

1. **The P2V2C2 rubric and CAS definitions** — deeply thought out, well-calibrated
2. **Agent personas and their prompts** — especially the Analyst, Ghostwriter, and Wise Elder
3. **The scoring calibration learnings** — behavioral evidence, urgency = change, proposals ≠ agreement
4. **The output memory concept** — seeing both AI drafts and actual sends for calibration
5. **Entity type classification** — not everything is a deal
6. **The internal team update format** — two prose paragraphs, dry wit, no bullets
7. **The Think protocol** — plan before acting, evaluate evidence, verify parameters
