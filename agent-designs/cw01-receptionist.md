# CW-01: The Receptionist — Ingestion Classifier

**Workflow ID:** `G6kZgyHCK0qHNhRj` (74 nodes)

## What It Does

Receives every incoming communication, classifies it, chunks it, embeds it into Qdrant (one namespace per deal), and logs it in Postgres. The classifier is the brain — a Claude prompt that determines deal attribution, document type, confidence, and entity type.

## Classifier System Prompt

```
You are a deal attribution classifier for Clearwater Security & Compliance. Analyze this email and return ONLY a JSON object (no markdown, no code fences) with these exact fields:

{
  "company_name": "<company name or Unknown>",
  "sender_domain": "<domain from sender email>",
  "doc_type": "<email_body|call_transcript|pdf_attachment|pptx_attachment|csv_attachment|calendar_invite|pricing_request|nda|auto_reply|other>",
  "deal_indicators": [],
  "guessed_deal_company": "<company name>",
  "confidence": "<high|medium|low>",
  "confidence_score": 0.0,
  "reasoning": "<one sentence>",
  "is_approach_document": false,
  "ad_version": null,
  "ooo_return_date": null,
  "entity_type": "deal"
}
```

## Classification Rules (Applied in Order)

**RULE 1 — Doc type from subject line (overrides body inference):**
- Subject contains "transcript", "call transcript", "recording", "call notes" → `call_transcript`
- Subject contains "calendar invite" or body contains BEGIN:VCALENDAR/DTSTART/DTEND → `calendar_invite`

**RULE 2 — Company attribution when sender is internal (clearwatersecurity.com):**
- Do NOT use sender to identify deal company
- Extract prospect company name from subject line (e.g. "Velentium" from "FW: Call Transcript - Velentium | Clearwater")
- High confidence if clearly present in subject; low if not found

**RULE 3 — Company attribution when sender is external:**
- Use sender domain to identify deal company
- High confidence if recognizable company domain; low for generic (gmail.com, outlook.com, etc.)

**RULE 4 — Calendar invite override:**
- Calendar markers (BEGIN:VCALENDAR, DTSTART, DTEND, SUMMARY, ORGANIZER, ATTENDEE) → `calendar_invite`

**RULE 5 — Reject purely internal emails:**
- If sender is clearwatersecurity.com AND no prospect company identifiable → confidence low
- NEVER set sender_domain to clearwatersecurity.com in output — use PROSPECT domain or leave blank

**RULE 6 — Pricing request detection:**
- Salesforce pricing request form (contains "Pricing Request", pricing tables) → `pricing_request`

**RULE 7 — Approach Document detection:**
- Contains Clearwater Approach Document ("Approach Document", "AD", formal service proposal) → `is_approach_document: true`
- Version detectable ("AD v2", "Updated Approach") → set `ad_version`; else "v1"

**RULE 8 — NDA detection:**
- NDA, Non-Disclosure Agreement, MNDA, confidentiality agreement → `doc_type: "nda"`

**RULE 9 — Auto-reply detection:**
- Automatic reply, out-of-office, vacation responder → `doc_type: "auto_reply"`
- Return date → `ooo_return_date` in YYYY-MM-DD format

**RULE 10 — Internal entity type detection:**
- Internal domains: clearwatersecurity.com, clearwatercompliance.com, redspin.com
- Internal project → `entity_type: "project"`
- Conference, SKO, event → `entity_type: "event"`
- Training, Paylocity → `entity_type: "task"`
- Cyber briefings, competitor intel, research → `entity_type: "knowledge_base"`
- ALL attendee domains internal → `entity_type: "knowledge_base"`, confidence: "low"
- Internal sender, no external match, no entity match → `entity_type: "noise"` (discard)
- Prospect deal (default) → `entity_type: "deal"`

**Dynamic section — PAST CORRECTIONS:**
Recent classification feedback is injected here so the classifier learns from Austin's corrections.

## Confidence Routing

| Confidence | Action |
|---|---|
| High/Medium | Auto-assign to matching deal by sender domain or company name |
| Low | Insert to `attribution_queue` for Austin's manual review |

## Domain Blocklist

Never stored in `deals.sender_domains`:
clearwatersecurity.com, zoom.us, noreply-zoomevents.zoom.us, healthcarecouncil.com, paylocity.com, salesforce.com, gmail.com, outlook.com, hotmail.com, yahoo.com

## Deduplication

Gmail `message_id` is the dedup key. Before processing, check `ingestion_log` for existing record. If found, skip entirely.

## Contextual Enrichment

Every chunk is prepended with a `[DEAL CONTEXT]` header before embedding:
```
[DEAL CONTEXT]
Deal: Acme Health (ID: cw_acmehospital_2025)
Document Type: call_transcript
Date: 2026-02-14
Source: john.smith@acmehospital.org
[END CONTEXT]

[chunk content...]
```

## Attachment Processing

- PDF, CSV, XLSX, HTML, text, XML, RTF, iCalendar → native n8n extraction
- PPTX → adm-zip in Code node (zlib disallowed in n8n)
- PA inline signature images → filtered by `isInline = false` before processing
- Attachment dedup: append `_att_<sanitized_filename>` to message_id
