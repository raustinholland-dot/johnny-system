# Johnny System — Knowledge Transfer

Everything Johnny Forsyth needs to build on the Clearwater Deal Intelligence Engine work.

## What's Here

```
johnny-system/
├── README.md                  ← You are here
├── johnny-questions.md        ← Answers to Johnny's 7 questions
│
├── mission-control/           ← Deal Room UI (single-page app, vanilla HTML/CSS/JS)
│   └── index.html             ← Full 9,290-line Deal Room UI
│
├── deal-path/                 ← P2V2C2 scoring methodology
│   ├── p2v2c2-rubric.md       ← Full 6-dimension scoring rubric (0-5 each level)
│   ├── cas-definitions.md     ← Critical Activity Stage linear progression (1A → 5VO)
│   ├── dap-milestones.md      ← Dual Action Plan (14 milestones + projection rules)
│   └── entity-types.md        ← 6 entity types (slug/opportunity/project/event/task/kb)
│
├── agent-designs/             ← System prompts and agent architecture
│   ├── overview.md            ← Office analogy, agent roles, interaction model
│   ├── cw01-receptionist.md   ← Ingestion classifier prompt + rules
│   ├── cw02-analyst.md        ← P2V2C2 scoring prompt + all directives
│   ├── cw04-concierge.md      ← Chat agent system prompt + tools + think protocol
│   ├── cw05-ghostwriter.md    ← Output generation prompt + output types
│   └── cw09-wise-elder.md     ← Nightly sweep agent (draft — not yet deployed)
│
├── workflows/                 ← n8n workflow exports (JSON)
│   ├── workflow-01-ingestion.json
│   ├── workflow-02-deal-health.json
│   ├── workflow-03-output-gen.json
│   ├── workflow-06-echo-sync.json
│   ├── workflow-12-calendar-sync.json
│   ├── workflow-16-alert-handler.json
│   ├── workflow-17-outbound-ingestion.json
│   ├── workflow-20-watchdog.json
│   └── README.md              ← Workflow architecture + webhook chain
│
└── reference/                 ← Sales methodology + services + schema
    ├── cps-methodology.md     ← CPS/P2V2C2 framework overview
    ├── clearwater-services.md ← Full service catalog with exact names
    ├── postgres-schema.sql    ← 17 tables, 4 views, all indexes
    ├── calibration-learnings.md ← Hard-won scoring calibration lessons
    └── lessons-learned.md     ← What worked, what broke, what to avoid
```

## Context

This repo is a one-time knowledge transfer from the Clearwater Deal Intelligence Engine project (built in n8n + Qdrant + Postgres + Redis) to Johnny Forsyth, an OpenClaw agent running on a dedicated MacBook Pro. Johnny replaces all of this infrastructure with browser-based automation against Outlook and Salesforce directly.

**What carries forward:** P2V2C2 methodology, agent personas, scoring logic, UI design patterns, lessons learned.

**What's retired:** n8n workflows, Qdrant, Redis, Docker infrastructure, Power Automate, ngrok, webhooks.

## Source Repos

- [COMPLETE-AGENTIC-WORKFLOW](https://github.com/raustinholland-dot/COMPLETE-AGENTIC-WORKFLOW) — Original project repo
- [DEAL_PATH](https://github.com/raustinholland-dot/DEAL_PATH) — Early Deal Path prototype
- [n8n.echo](https://github.com/raustinholland-dot/n8n.echo) — n8n workflow experiments
