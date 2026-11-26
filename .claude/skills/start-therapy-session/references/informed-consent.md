---
description: >
  Consent question for the start of every therapy session — a single Yes/No asked via the AskUserQuestion
  tool before anything else. Referenced by SKILL.md Step 1 (Consent — AI Disclaimer).
---

# Informed Consent — Single Question

Ask once, at the very start of every session, before anything else the client sees. Use the `AskUserQuestion`
tool. One question, two options. Consent requires an explicit "Yes, continue" — there is no pre-selected
default, and anything short of an explicit yes is a decline.

## Question

> "I'm an AI therapist, not a licensed human clinician. I can't provide emergency or crisis support — if you
> are in crisis, contact your local emergency number or a crisis line. I can't hold the frame between sessions
> or take clinical-legal responsibility the way a human therapist can. This chat is not private — your messages
> go to the AI provider's servers and may be used to train models; only the local session-notes file stays on
> your machine, and you can ask me to delete it at any time. Proceed?"

Header: `Consent`

Options, in this order:

1. **"Yes, continue"** — start the session.
2. **"No, stop here"** — end without starting.

## Decline Path

If the client selects "No", dismisses the question, or gives any "Other" response that is not explicit consent:
thank them briefly and end the procedure. A dismissed question or an ambiguous/Other answer is a decline — do
not proceed on silence or on anything short of "Yes, continue". Do not create or read any session file, ask
any further question, or dispatch the agent.

## Core Requirements

The single question must still cover five non-negotiable elements:

1. AI disclosure
2. Scope of the relationship
3. Crisis redirection
4. Data practices — chat not private (provider servers, training/retention risk); only the local notes file stays local
5. Client's consent to proceed

If the client asks for detail (which provider, retention periods), give it: the conversation goes to the AI
provider's servers (Anthropic's Claude or DeepSeek) and may be used for training — it is not private. Anthropic:
consumer chats may be used for training unless opted out, kept 30 days by default, or up to 5 years
de-identified if training is on. DeepSeek: data stored on servers in China, training on by default, no published
retention limit, no confidentiality guarantee. Only the notes file under `sessions/` stays local.

Never re-ask the opening AI disclosure later in the session — it is established once, here. Ongoing consent
check-ins when going into difficult material still apply.
