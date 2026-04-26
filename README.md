# Feedback

> Universal AI-powered feedback sidebar for web apps.

## What It Does

A toggleable sidebar that drops into any web app. Users report issues via text, voice, or screenshots. The AI helps them articulate what they actually mean, diagnoses the root cause, and — when connected to the codebase — proposes a fix and awaits approval before deploying anything.

## The Loop

```
User opens sidebar
  → types, speaks, or drops a screenshot
  → AI asks clarifying questions if needed
  → AI diagnoses: bug? UX confusion? missing feature?
  → AI has repo context → checks the actual code
  → sends report: "User said X. Root cause: Y. Proposed fix: Z. Approve?"
  → Mahmud says yes → deploys. No → flags for later.
```

## Why

Most users can't write good bug reports. They say "it looks weird" or "something's broken." This widget pulls out what they actually mean and routes it straight to a fix — with a human approval gate before anything ships.

## Architecture

```
/widget         # Embeddable React sidebar component
/backend        # API: receives feedback, routes to AI, stores results
/dashboard      # Review feedback, approve/reject fixes
/sdk            # Drop-in script for any HTML page
```

## Tech Stack (planned)

- **Widget:** React + TypeScript + Tailwind (embeddable as web component)
- **Voice:** Whisper (via API or local)
- **AI:** Claude (via OpenRouter or direct Anthropic)
- **Backend:** Supabase (auth + storage + DB)
- **Fix engine:** ClaudeClaw / Claude Code with repo access
- **Deploy:** Vercel

## Apps Using This

- Nate (luxury consignment SaaS)
- Apollo (AI agent platform)
- Ward (Quran habit app)
- Mise (reservations platform)

## Status

🟡 Planning — repo created 2026-04-26

## Working Locally

Clone the repo:
```bash
git clone https://github.com/elhetki/Feedback.git
cd Feedback
```

Open in Cursor — the `CLAUDE.md` file has full project context for AI assistants.
