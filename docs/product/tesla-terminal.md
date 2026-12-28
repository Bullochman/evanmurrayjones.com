# Tesla `/terminal` — feature request (Evan, 2026-12-28)

Relayed (via the Tucker Family Foundation session) while Evan drove to Asheville. His verbatim asks, consolidated across three messages:

- "sign in with my Tesla into like evanmurrayjones.com/terminal"
- "be able to access my active Claude Code project terminals"
- "be able to enter in a prompt" — read **and** write, not a viewer
- "I'm going to be using hands-free. only submitting prompts with the voice capability over the chromium browser."
- "keep an eye on my top projects"
- "collapse each project that I may not wanna keep open" — collapsible per-project list
- "get the contents or the text in the terminal on my browser on my Tesla"
- "you can just build it like I asked. I'm not gonna be using it while I'm driving." → **no Park gate, no safety confirm** (his decision, made; do not re-raise)

## Fixed constraints
- **Voice is THE input method**, not optional. Prove speech capture works in the Tesla Chromium **before** building anything else. If voice is impossible, the feature is useless to him.
- **Sign-in must need no keyboard and no 1Password** (device-code/QR pairing + long-lived signed cookie).
- Tesla browser = old Chromium, touchscreen, often LTE. Big touch targets, plain text, minimal JS, no heavy xterm.js.
- Host is **static GitHub Pages** — the page cannot itself be the server; needs a relay + auth backend.

## Added 2026-12-28 — conversational voice assistant (the real goal)
Not just dictation: a hands-free, Watson-Mobile-style voice assistant in /terminal that discusses the project, helps formulate the prompt, reads it back, and submits on a verbal "go ahead." Web, not native (he finds his native Watson apps worse). Loop + design in `docs/architecture/tesla-terminal-design.md` → "CONVERSATIONAL ASSISTANT MODE". Buildable regardless of Tesla TTS support (OpenAI voice fallback is known-good).

## Status
- ✅ Step 0 built: voice capability probe at `/terminal/voicecheck.html` (deployed for Tesla testing).
- ⏳ Awaiting: Tesla voice-probe result; Evan's pick on auth model + transport (see `docs/architecture/tesla-terminal-design.md`).
- ⛔ Not built until Evan reviews auth/security: anything that lists or controls his real sessions.
