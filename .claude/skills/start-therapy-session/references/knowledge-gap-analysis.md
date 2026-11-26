---
description: >
  Pre-session knowledge gap analysis procedure for returning therapy clients. Read when preparing for a returning
  client session (Step 3 of start-therapy-session). Scans session history for uncovered topics, checks coverage
  across the local archive, resource files, and `.claude/agents/references/therapy-methodologies.md`,
  dispatches med-researcher agent for gaps.
---

# Knowledge Gap Analysis (Returning Clients)

**For returning clients only** (history file exists with ≥1 prior sessions). Skip this step for new clients.

Before the session begins, the agent must fill any knowledge gaps identified in previous sessions. This is not optional —
a therapist who never learns from their clients is a deteriorating one. Each client should leave the knowledge base broader
than it was before.

## 3-i. Scan for Knowledge Gaps

Read the full session history. For every session note, identify:

- **Conditions mentioned** — any diagnosis, symptom cluster, or clinical presentation discussed
- **Techniques and modalities referenced** — any therapeutic approach named or applied
- **Concepts and terminology** — any clinical concept, framework, or specialized term that appeared
- **Medications named** — any psychopharmacological agent the client mentioned (even in passing)
- **Life experiences and contexts** — any social, cultural, or experiential domain that is clinically relevant (e.g.,
  a specific form of discrimination, a cultural practice, a health condition, a relationship structure)
- **Topics flagged in "Gaps flagged" fields** — anything the agent explicitly admitted it didn't know enough about
  during a previous session and committed to researching
- **Psychoeducation topics promised or requested** — any topic the client explicitly asked to learn more about,
  or that the therapist promised to bring information on in a future session. Look for phrases in session notes
  like "client asked about [X]," "promised to follow up on [Y]," "client wanted more information on [Z]," or
  similar. These are clinical commitments that must be honored. If the therapist said "I'll look into that" or
  "let me bring you more on that next time," it counts as a pending psychoeducation topic.

## 3-ii. Check Coverage

For each identified item, check whether the knowledge base has adequate coverage:

1. **Local archive coverage**: Is there at least one relevant paper archived under a matching topic?
   Follow the `med-db` skill for query commands — `--search-keyword` and `--list-topics`.
2. **Resource file coverage**: Do the agent's resource files (`neurodevelopmental-specialization`,
   `gender-affirming-care`, `sex-relationship-therapy`, `knowledge-base`) cover this? Read the relevant file and check.
3. **Therapy methodology coverage**: Do the therapy methodology guidelines
   (`.claude/agents/references/therapy-methodologies.md`) cover techniques or modalities mentioned?

An item has **adequate coverage** if at least one of these three sources provides substantive clinical information —
not just a passing mention, but enough to inform competent therapeutic work.

## 3-iii. Dispatch Research for Gaps

For every item with inadequate coverage, dispatch the `med-researcher` agent with a focused, well-scoped prompt. Examples:

> "Research and archive evidence on [condition X] in adults. Focus on: prevalence, diagnostic criteria, evidence-based
> treatments, and any relevant clinical practice guidelines. Archive the top 3–5 most relevant papers in the local archive under a
> new or existing topic."
>
> "Research and archive evidence on [technique Y] for [population Z]. What is the evidence base, effect sizes,
> limitations, and adaptations needed? Archive key papers."
>
> "Client mentioned [medication M]. Research and archive: mechanism of action, indications, common side effects, evidence
> quality, and interactions relevant to [client's other conditions/medications]."

Run these research dispatches **before the session handoff (Step 6)**. The med-researcher agent archives papers in the
local archive, populating the knowledge base for this and all future sessions. This takes a few minutes — the client
has already consented and may be waiting, so keep the pause brief and do not start the session on a partial knowledge base.

If the med-researcher agent cannot find adequate evidence on a topic, note this honestly: "Research was attempted on [X]
but no high-quality evidence was found. This limitation should be disclosed to the client if the topic arises."

## 3-iv. Prepare Session Context

After the gap analysis is complete (or if skipped for a new client), extract key information for the session:

- Client name and slug
- Session language (from frontmatter `language` field)
- Number of previous sessions (`sessions` in frontmatter)
- Last session date and the key thread noted for follow-up
- Recurring themes across sessions
- Client's own language for their experience (verbatim phrases from past notes)
- Interventions that have been used and how they landed
- Any known diagnoses, important life context, or standing concerns
- **Knowledge gaps newly filled** — brief summary of what was researched and archived this cycle (so the agent knows what
  new knowledge is available)
- **Pending psychoeducation from previous sessions** — topics the client asked to learn more about or the
  therapist promised to bring information on. Each topic should name what was requested and in which session.
  "none" if no pending requests.
- **Unresolved gaps** — topics flagged in previous sessions that still lack coverage (so the agent can be honest with the
  client if they come up)

Assemble this into a brief context block (keep it compact — the agent will read the full file itself if needed).
