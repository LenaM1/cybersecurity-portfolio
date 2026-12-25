# Inbox Triage & Digest — Build Runbook

Dec 25, 2026 · @Lenam

An AI automation built in self-hosted n8n that reads incoming emails, classifies each one, summarises it, and (once finished) drops a tidy morning digest into email or Slack. This is the first automation in the SME-automation track a sellable service and a portfolio piece.

## What it does

Reads an email → classifies it as **Newsletter / Invoice / Action-needed / Other** → writes a 2-sentence summary → (to come) logs it and sends a daily digest. Google Gemini is the AI brain, running on the free tier.

## The pattern behind it (reusable)

Every automation in the starter list is the same four-step pipeline:

**TRIGGER → EXTRACT → REASON (LLM) → ACT**

Once this works, the same shape builds a receipt logger, a slide-deck drafter, or a price monitor — only the *trigger* and the *action* change. The brain in the middle stays the same.

## What’s built so far ✅

The full AI classification core, tested and working:

1. **Manual trigger** — “When clicking Execute workflow” (for testing).
2. **Edit Fields (Set)** node holding a sample email in a field called `emailText`.
3. **Basic LLM Chain** node with the triage prompt.
4. **Google Gemini Chat Model** (a Flash model, free tier) attached as the brain.

**Tested result** on a sample email:

```json
{"category": "Action-needed", "summary": "The recipient is required to RSVP for the Q4 webinar by Friday to secure their attendance. Additionally, the email includes an attached invoice for €240 that must be paid by January 5."}
```

Clean JSON, correct category, accurate summary — production-quality output.

## How to run / resume it

**1. Start n8n** (Docker Desktop must be running first):

```bash
docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Then open `http://localhost:5678` and log in with your local owner account. (Self-hosted = no password reset email, so keep those credentials safe.)

**2. The workflow** `Inbox Triage` is saved in n8n with the four nodes above already wired.

**3. Gemini credential:** created from a free **Google AI Studio** API key (`aistudio.google.com` → Get API key). Stored encrypted in n8n’s local credential vault. Model = a `gemini flash` variant.

## The triage prompt (reusable)

Lives in the Basic LLM Chain node, with *Source for Prompt* set to **Define below**:

```
You are an email triage assistant. Read the email below and reply with ONLY a JSON object, nothing else.

Classify it as one of: Newsletter, Invoice, Action-needed, Other.
Then write a 2-sentence summary.

Reply exactly in this format:
{"category": "<category>", "summary": "<2 sentences>"}

Email:
{{ $json.emailText }}
```

## What’s left to do

- [ ] **Gmail hookup** — set up a Google Cloud OAuth app (project + consent screen + client ID/secret), then swap the manual trigger for a **Gmail Trigger** so it reads real incoming mail. (\~15–20 min; the fiddliest step.)
- [ ] **Parse the JSON** — the output is currently a JSON *string* in a `text` field. Add a Structured Output Parser or a small Code node to split it into real `category` and `summary` fields.
- [ ] **Store summaries** — append each `{date, sender, category, summary}` to a Google Sheet.
- [ ] **Morning digest** — a second workflow on a Schedule Trigger reads the sheet, asks Gemini to group the last 24h into a clean digest, and sends it to email/Slack.
- [ ] **Polish** — add error handling and record a 60-second Loom of it running (this becomes the sales asset).

## How to turn it into income

- **Package:** “AI inbox digest, set up on your own system” — **€150–250** setup + optional **€25/mo** to host & maintain.
- **Who buys:** busy founders and small teams drowning in email; local SMEs that haven’t adopted AI yet.
- **The pitch:** the 60-second Loom demo does the selling. Build one polished version, show the before/after, quote a flat fee.