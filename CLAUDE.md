# CLAUDE.md — Feedback Project Context

## What This Is
**Feedback** — a universal AI-powered feedback sidebar that drops into any web app.

Users open a sidebar, report issues via text/voice/screenshot. The AI helps articulate unclear feedback, diagnoses root causes, checks the actual codebase, and proposes fixes — but always asks for human approval before deploying.

## The Approval Loop (non-negotiable)
AI never auto-deploys. The flow is always:
1. User reports issue
2. AI diagnoses + proposes fix
3. Report sent to Mahmud: "Here's what's wrong, here's the fix. Approve?"
4. Mahmud says yes → deploy. No → flag.

## Owner
**Mahmud** (Tony) — Hamburg, Germany. Building this for his own apps first, then potentially as a standalone product.

## Target Apps
- **Nate** — luxury consignment SaaS (`elhetki/nate`, Supabase: hbgqkqqfrmobpsnmlvqj)
- **Apollo** — AI agent platform (`elhetki/Apollo`, Supabase: yszlhysisumjhowvueio)
- **Ward** — Quran habit app (`elhetki/Ward`, Supabase: rspnumcdyrupaohrpios)
- **Mise** — impossible reservations platform (`elhetki/Mise`, Supabase: gzzrmjhrspbbxlytqeya)

## Architecture Plan

### `/widget` — The Sidebar Component
- React + TypeScript + Tailwind
- Toggleable (floating button → sidebar slides in)
- Inputs: text, voice (whisper), screenshot, file upload
- AI clarification loop: if feedback is vague, ask "do you mean X or Y?"
- Works as web component so it embeds in any stack

### `/backend` — API Layer
- Receives feedback submissions
- Routes to AI for diagnosis
- Stores in Supabase (feedback table with: app_id, user_id, page_url, input_type, raw_input, transcription, diagnosis, proposed_fix, status, created_at)
- Sends approval request to Mahmud via Telegram

### `/dashboard` — Review Interface
- List of feedback items with status (pending / approved / rejected / deployed)
- Mahmud sees: what user said → what AI diagnosed → proposed fix
- One-click approve/reject
- Shows deployment status after approval

### `/sdk` — Drop-in Script
- Single `<script>` tag that any HTML page can include
- Accepts config: `appId`, `userId`, `repoUrl`, `apiKey`

## Key Design Decisions
- **Voice-first:** Many users articulate better by speaking. Whisper transcription on the backend.
- **Clarification before diagnosis:** Don't assume. Ask one clarifying question if the feedback is ambiguous.
- **Human gate:** No fix ships without explicit approval. This is a feature, not a limitation.
- **Context-aware:** Widget knows which page the user is on, who they are, and passes that to the AI.

## Tech Stack
- Widget: React 18 + TypeScript + Tailwind + Vite
- Backend: Next.js API routes or Supabase Edge Functions
- DB: Supabase (PostgreSQL + RLS)
- AI: Claude via OpenRouter (`OPENROUTER_API_KEY` in .env)
- Voice: Whisper API or faster-whisper on VPS
- Notifications: Telegram bot → Mahmud's chat
- Deploy: Vercel

## Environment Variables Needed
```
OPENROUTER_API_KEY=
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=6670320636
```

## Workspace (VPS)
Full project context at `/root/.openclaw/workspace/`
- `MEMORY.md` — long-term memory
- `SOUL.md` — personality + rules
- `ACTIVE-TASKS.md` — task queue
- `memory/projects/` — per-project context

## Status
🟡 Planning phase — created 2026-04-26
Next: finalize data model, build widget MVP
