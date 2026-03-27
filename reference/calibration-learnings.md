# Scoring Calibration Learnings — Hard-Won

These were learned through production scoring of ~25 active deals over several months.

## DO's

1. **Score what evidence supports** — not what you can prove with a literal confession. Behavioral evidence, stated intent, roles, titles, and context all count.

2. **Behavioral evidence counts** — A VP who owns the evaluation timeline and defines the problem IS functioning as a PES, even if nobody said "executive sponsor."

3. **Urgency is Change evidence** — An external deadline (contract renewal, audit cycle, board mandate) that creates real pressure to decide = valid Change evidence, even without explicit PES commitment.

4. **Recency rule** — When evidence conflicts across documents, the most recent document is ground truth. Always cite the date and doc_type.

5. **RAG query language must be concrete** — Abstract queries miss evidence. Add specific terms: "contract renewal, MSP renewal timing, audit deadline, board mandate."

6. **Use top-k=8 in vector search** — top-k=5 drops key evidence that changes scores.

7. **PE/board involvement is a strong signal** — Institutional backing = accelerated decision authority. Score PE Sponsor dimension separately.

## DON'Ts

1. **NEVER say "be conservative"** — Telling the scorer to be conservative kills scores across the board. The goal is accurate calibration, not conservatism.

2. **NEVER score Clearwater proposals as prospect agreement** — `clearwater_proposal` docs show what Clearwater OFFERED, not what the prospect AGREED to. Only score agreement from prospect's own words.

3. **NEVER assign Champion to most senior person** — Champion = internal advocate BELOW PES. The person running evaluation = PES, not Champion.

4. **NEVER use Clearwater staff as prospect roles** — Jeremy Hughes, Alan Gush, Steve Akers, Brian McManamon, Heather Hanson, Dawn Morgenstern, Wes Morris are NEVER Champion/PES/ES/DM.

5. **NEVER leave DAP dates blank** — If not explicitly agreed, project logical future dates using standard sales cadence.

6. **NEVER give tactical next steps** — `next_step` is strategic ("Reestablish timing and need"), not tactical ("Send Greg a follow-up email").

## Internal Team Update Tone

Two paragraphs of prose. NO bullets, NO headers. Treat deal mechanics with serious, almost exaggerated reverence. Subtle dry sarcasm for corporate behaviors, delays, client indecision.

**Good example:** "Velentium operates in a state of stable but fragile equilibrium, currently reliant on an incumbent provider for both operational support and compliance oversight. The dialogue reveals a critical structural tension — a 'fox guarding the hen house' scenario — where Travis recognizes the lack of independent governance required for long-term organizational resilience."

## Formatting in Agent Responses

Claude Sonnet in agent mode strongly defaults to markdown (###, ---, emojis, tables). Prompt-only approach is insufficient even with rules at top AND bottom. Solution: post-processing Code node to strip markdown before returning to chat widget.

Redis chat memory can poison sessions with old formatting. Flush after prompt changes.
