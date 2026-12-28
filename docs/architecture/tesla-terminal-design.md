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

**Step 1 — Voice path, decided by the probe:**
- If Web Speech works → transcribe in-browser, free, zero backend for voice. Best case.
- If not → **MediaRecorder → POST audio to a transcription endpoint** (Whisper on Lightsail, or Claude API). Robust, platform-independent.
- Last resort → phone-as-mic paired to the session.

**Step 2 — Transport / relay.** DECISION NEEDED (see below).

**Step 3 — Auth.** DECISION NEEDED (see below).

**Step 4 — UI shell.** Collapsible per-project cards (ListAgents gives name / kind / busy-idle — the inventory for free), plain-text terminal view (tail of each session's output, polled or SSE), sticky voice prompt bar. Large touch targets, dark, light JS.

**Step 5 — Write path.** Voice → text → deliver as a prompt to the chosen session (same mechanism these cross-session prompts already use). Show a confirm of what was heard before it sends (not a *safety* gate — just so a misheard prompt isn't fired blind; Evan's hands-free, he can't easily fix a wrong send).

## DECISION 1 — Transport
- **A. Ride the existing Remote Control relay.** His sessions already relay prompts between machines (that infra is literally delivering these messages). If it exposes an authenticated cloud endpoint, /terminal rides it — least new code, reuses a trusted path. **Recommended** — pending a look at what Remote Control actually exposes.
- **B. New tiny relay** on his Lightsail box (he already runs one) behind a Cloudflare tunnel; Mac agent connects out, Tesla connects in. More control, more to build/secure.

## DECISION 2 — Auth (no keyboard, no 1Password)
- **A. Device-code pairing + long-lived signed cookie (Recommended).** Tesla shows a short code; he approves once from his Mac (or phone); server sets a signed, long-lived httpOnly cookie on the Tesla. Never types a password again. Revocable from the Mac.
- **B. One-time QR** generated on the Mac, embedding a signed token; scanning sets the same cookie. Fine if the Tesla can scan — but it can't easily, so QR is better shown→typed... which defeats "no keyboard." A-over-B.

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
