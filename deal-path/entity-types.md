# Entity Types — 6 Deal Types

Not everything that enters the system is a deal. The `deal_type` column on the `deals` table classifies entities.

## Types

| Type | In Pipeline? | Scored? | Has End Date? | Notes |
|---|---|---|---|---|
| **slug** | No | No | Converts to opportunity | Pre-opportunity placeholder, becomes opportunity after discovery call |
| **opportunity** | Yes | Yes | Yes (close_date) | Active deal, full P2V2C2 scoring, DAP tracking |
| **project** | No | No | Yes | Resolution-oriented internal work (e.g., client project tracking) |
| **event** | No | No | Yes | Date-bound (conferences, SKOs), prep work + outreach |
| **task** | No | No | Recurring | Simple internal obligation with deadline |
| **knowledge_base** | No | No | No | Ongoing categorized buckets, never closes |

## Naming Convention

| Type | Pattern | Example |
|---|---|---|
| Deal (slug/opp) | `cw_[company]_[YYMMDD]` | `cw_velentium_260312` |
| Project | `cw_proj_[name]_[YYMMDD]` | `cw_proj_north_easton_260312` |
| Event | `cw_evt_[name]_[YYMMDD]` | `cw_evt_scale_healthcare_260312` |
| Task | `cw_task_[name]_[YYMMDD]` | `cw_task_paylocity_training_260312` |
| Knowledge Base | `cw_kb_[category]` | `cw_kb_cyber_briefings` (NO date — content accumulates) |

## Classifier Routing Priority

1. Sender domain matches `sender_domains` on active deal → route to deal
2. Sender domain matches project or KB → route there
3. Subject/body context matches known project/KB name → route there
4. Sender is `@clearwatersecurity.com` with no external recipients → check subject/body for project/KB match, otherwise discard as noise
5. No match → attribution queue for Austin's review

## Chat Agent Scoping

- **Opportunity selected:** RAG queries scoped to that deal's Qdrant namespace
- **Knowledge base selected:** Queries scoped to that KB namespace
- **No deal selected ("pipeline mode"):** Cross-deal queries, pipeline summaries
- All queries also search `cw_kb_*` namespaces for supplementary context
