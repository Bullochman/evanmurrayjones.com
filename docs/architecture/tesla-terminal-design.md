# Tesla `/terminal` — architecture & plan

## The core problem
`evanmurrayjones.com` is **static GitHub Pages**. A page there is just HTML/JS in a browser. It cannot:
- hold a server-side login/session,
- reach Evan's Mac (not publicly addressable),
- keep a live connection to his Claude Code terminals.

So the feature is really **three parts**, only the first of which lives on the static site:
1. **Front-end** (static, on evanmurrayjones.com/terminal) — the Tesla UI.
2. **Relay** — a public endpoint the Mac dials *out* to and the Tesla dials *in* to; passes terminal text out and prompts in.
3. **Auth** — proves the Tesla is Evan, with no keyboard.

## Build order (voice-first, per Evan)
**Step 0 — Voice probe (DONE, deployed).** `/terminal/voicecheck.html`. Tells us whether the Tesla Chromium has `webkitSpeechRecognition`, mic (`getUserMedia`), and in-page recording (`MediaRecorder`). Everything branches on this. Evan tests it at a charger and screenshots the pills.

**Step 1 — Voice path — DECIDED BY TESLA TEST (Evan, 2026-12-28):**
- ❌ **Built-in Web Speech is DEAD on the Tesla** — `webkitSpeechRecognition` throws a **"network" error** (its speech backend is blocked in the car). Do not rely on it.
- ✅ **Mic + in-page recording (getUserMedia + MediaRecorder) WORK** on the Tesla.
- → **PATH = record-and-transcribe:** MediaRecorder captures audio → POST to our authenticated backend → **OpenAI Whisper** (OPENAI_API_KEY already in ~/claudecode/.secrets.env) → text → send as prompt. Key stays server-side, NEVER in the static page.
- **UX LOCKED:** single **tap to start, tap to stop** — no press-and-hold (Web Speech's stop-on-silence is what made it feel like holding). MediaRecorder runs until he taps stop.
- Status text must be **large and persistent** (he reported it flashed too briefly to read) — fixed in voicecheck.html.

**Step 2 — Transport / relay.** DECISION NEEDED (see below).

**Step 3 — Auth.** DECISION NEEDED (see below).

**Step 4 — UI shell.** Collapsible per-project cards (ListAgents gives name / kind / busy-idle — the inventory for free), plain-text terminal view (tail of each session's output, polled or SSE), sticky voice prompt bar. Large touch targets, dark, light JS.

**Step 5 — Write path.** Voice → text → deliver as a prompt to the chosen session (same mechanism these cross-session prompts already use). Show a confirm of what was heard before it sends (not a *safety* gate — just so a misheard prompt isn't fired blind; Evan's hands-free, he can't easily fix a wrong send).

## ✅ DECISIONS LOCKED (Evan, 2026-12-28): "Both" = A/A
- **Transport = A** — ride the existing Remote Control relay.
- **Auth = A** — device-code pairing + long-lived signed cookie. NOT a username/password form (he never types in the car): Tesla shows a code → he approves once from Mac/phone → cookie persists.
- The live `/terminal/voicecheck.html` probe needs **no login** — it controls nothing; he can open it directly to test voice.

## CONVERSATIONAL ASSISTANT MODE (Evan, 2026-12-28) — the real goal
Evan wants more than dictation: a **hands-free voice assistant inside /terminal, Watson-Mobile style**. He talks → it discusses the project with him → it helps **formulate the prompt** → reads back what it will send → he says "yep, go ahead" → it submits to the chosen session → confirms out loud. Eyes-free, voice-only. He specifically wants the **web** version (his native iOS/Mac Watson apps feel worse).

**Loop (all through the authenticated relay backend):**
1. **Listen** — MediaRecorder captures (proven on Tesla).
2. **Transcribe** — OpenAI Whisper (server-side key).
3. **Converse** — Claude (ANTHROPIC_API_KEY, server-side), given the selected session's recent terminal text + the running conversation, discusses and drafts/refines a prompt. ("Any AI agent work: read MaKayla's docs first" — mirror the Watson conversational pattern.)
4. **Talk back** — native `speechSynthesis` if the Tesla supports it (probe added to voicecheck.html — "Tap to hear it talk back"), else **OpenAI TTS → audio element** (playback already proven on Tesla). So talk-back works regardless.
5. **Confirm & submit** — assistant proposes; on a verbal "go ahead / yep / submit" it calls sendPrompt(session, text); confirms out loud. A spoken read-back before submit is the guard against a misheard prompt (not a safety gate — his hands-free, can't easily undo a wrong send).

**UI:** an "Assistant" toggle on each project card (or a global assistant bar) layered over the existing manual prompt box. Manual typing/dictation stays as the fallback.

**Prove-first:** TTS probe shipped. Native-vs-server TTS is nice-to-know, NOT blocking (server fallback is known-good). The conversational layer is part of the backend build, not the static page (Claude/Whisper/TTS keys all stay server-side).

## DECISION 1 — Transport
- **A. Ride the existing Remote Control relay.** His sessions already relay prompts between machines (that infra is literally delivering these messages). If it exposes an authenticated cloud endpoint, /terminal rides it — least new code, reuses a trusted path. **Recommended** — pending a look at what Remote Control actually exposes.
- **B. New tiny relay** on his Lightsail box (he already runs one) behind a Cloudflare tunnel; Mac agent connects out, Tesla connects in. More control, more to build/secure.

## DECISION 2 — Auth (no keyboard, no 1Password)
- **A. Device-code pairing + long-lived signed cookie (Recommended).** Tesla shows a short code; he approves once from his Mac (or phone); server sets a signed, long-lived httpOnly cookie on the Tesla. Never types a password again. Revocable from the Mac.
- **B. One-time QR** generated on the Mac, embedding a signed token; scanning sets the same cookie. Fine if the Tesla can scan — but it can't easily, so QR is better shown→typed... which defeats "no keyboard." A-over-B.

## Transport feasibility — CONFIRMED (2026-12-28)
`ListAgents` from the relay session returns the full roster (interactive + Remote Control + cloud), each with name, kind, and live state (idle / busy / shell / offline). → the collapsible session list is free. `SendMessage(to: <session>, message: <prompt>)` is the write path (already how cross-session prompts arrive). **One gap:** `ListAgents` gives *state* but not the terminal *text*; "get the contents of the terminal" needs tailing each session's output/transcript — the one new backend piece to build. (Session names are sensitive — divorce, DNA, financial, etc. — so they are NEVER written into this public repo; the relay fetches them live at request time behind auth.)

## Security posture (firm)
This is a **public front door that can drive his AI agents**. So:
- The UI shell + real session control **do not go live** until Evan reviews the auth model.
- The relay must authenticate every read and write; no unauthenticated endpoint ever lists or controls a session.
- Cookie is httpOnly, signed, scoped, revocable; short idle re-auth is optional.
- The voice probe (step 0) is safe to be public now — it controls nothing and exposes nothing.

## What needs Evan (only this)
1. Test `/terminal/voicecheck.html` on the Tesla, screenshot the result.
2. Pick Transport (A vs B) and Auth (A vs B) — or bless the recommended A/A.
Everything else I can build and wire locally once those two are set.
