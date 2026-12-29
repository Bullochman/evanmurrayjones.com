# CLAUDE.md — EvanMurrayJones.com

## Project Overview

[What does this project do? Who is it for? What problem does it solve?]

**Domain:** [e.g., Healthcare, E-commerce, Internal Tools]
**Target Users:** [Who will use this]
**Status:** Setup Phase

---

## Tech Stack

| Decision | Choice |
|---|---|
| **Frontend** | [TBD] |
| **Backend** | [TBD] |
| **Database** | [TBD] |
| **Hosting** | [TBD] |

## Key Commands

| Command | Action |
|---------|--------|
| `npm run dev` | Start dev server |
| `npm run build` | Production build |
| `npm run deploy` | Deploy |

## Repository Structure

```
EvanMurrayJones.com/
├── src/
├── docs/
└── CLAUDE.md
```

## Rules

- Read this file before making changes
- All secrets go in `.env` (never committed)
- Document significant decisions in `docs/decisions/`
- Update this file as the project evolves

---

## Session Changes Log


### 2026-11-18 — Restart checkpoint

- **Current work:** Added Evan's own public "Add me to contacts" QR to the evanmurrayjones.com homepage and expanded the `/qr` Code Studio with new code types. Last session also notified Celia (Cecilia/Celia, +12059017622) about the new maker features.
- **State (all live & verified):**
  - Public contact QR live on homepage **Get in touch / #contact** section — business-only vCard. Card contains: Evan Murray Jones · Medical Resources, Inc. · work (205) 521-7337 · EvanJones@mdr.net · evanmurrayjones.com + mdr.net. **No address** (both Hoover home and 5th Ave S deliberately omitted); personal cell + AOL email excluded.
  - New files committed/pushed: `assets/contact/evan-contact-qr.png`, `contact/evan.vcf` (serves clean with `text/x-vcard`), plus `index.html` + `styles.css` edits. Verified live: png=200, vcf=200, QR image renders (1072px). Evan confirmed phone-camera scan "worked flawlessly" into contacts.
  - `/qr` Code Studio reworked into one clean chooser — Cecilia can build every code type (link, Wi-Fi, contact card, phone, text, email, map, event, barcode) with Personal/Business autofill on contact cards.
  - Feedback loop still running every ~4h.
  - Heads-up iMessage sent + delivered to Celia (ROWID 63686, iMessage, not downgraded).
- **In-progress:** None active — no active in-progress work at session end.
- **Next steps (optional, only if Evan asks):** Could regenerate the contact card with a different name variant ("Evan Jones") or swap email to evan@evanmurrayjones.com. Memory file `~/.claude/projects/-Users-evanjones-claudecode-EvanMurrayJones-com/memory/evanmurrayjones-code-studio.md` updated with the contact-QR notes.

### 2026-11-20 — Restart checkpoint

- **Current work:** No new activity since the 2026-11-18 checkpoint. Latest transcript activity is dated 2026-11-14 — nothing has changed in the session since. This is a maintenance/idle checkpoint ahead of a reboot.
- **State (all live & verified, unchanged from 11-18):**
  - Public business-only contact QR live on homepage **Get in touch / #contact** (vCard: Evan Murray Jones · Medical Resources, Inc. · work (205) 521-7337 · EvanJones@mdr.net · evanmurrayjones.com + mdr.net; **no address**, personal cell + AOL email excluded). Evan confirmed phone scan "worked flawlessly."
  - Files live: `assets/contact/evan-contact-qr.png` (1072px, renders), `contact/evan.vcf` (serves as `text/x-vcard`, 200), plus `index.html` + `styles.css` edits.
  - `/qr` Code Studio = one clean chooser; Cecilia can build link, Wi-Fi, contact card, phone, text, email, map, event, barcode — with Personal/Business autofill on contact cards.
  - Heads-up iMessage to Celia (+12059017622) sent + delivered 11-14 (ROWID 63686, iMessage, not downgraded).
  - Feedback loop still running ~every 4h.
- **In-progress:** None active.
- **Next steps (optional, only if Evan asks):** Regenerate contact card with "Evan Jones" name variant or swap email to evan@evanmurrayjones.com. Memory file `~/.claude/projects/-Users-evanjones-claudecode-EvanMurrayJones-com/memory/evanmurrayjones-code-studio.md` holds the detailed notes.

### 2026-11-22 — Restart checkpoint

- **Current work:** No new activity since the 2026-11-18/20 checkpoints. Transcript tail shows only the already-logged work (public contact QR + `/qr` Code Studio + Celia heads-up iMessage); nothing new has run. Idle/maintenance checkpoint ahead of a reboot.
- **State (all live & verified, unchanged):**
  - Public business-only contact QR live on homepage **Get in touch / #contact** (vCard: Evan Murray Jones · Medical Resources, Inc. · work (205) 521-7337 · EvanJones@mdr.net · evanmurrayjones.com + mdr.net; **no address**, personal cell + AOL email excluded). Evan confirmed phone scan "worked flawlessly."
  - Files live: `assets/contact/evan-contact-qr.png` (renders), `contact/evan.vcf` (serves as `text/x-vcard`, 200), plus `index.html` + `styles.css` edits.
  - `/qr` Code Studio = one clean chooser; Cecilia (Celia, +12059017622) can build link, Wi-Fi, contact card, phone, text, email, map, event, barcode — Personal/Business autofill on contact cards.
  - Heads-up iMessage to Celia delivered (ROWID 63686, iMessage, not downgraded).
  - Feedback loop still running ~every 4h.
- **In-progress:** None active.
- **Next steps (optional, only if Evan asks):** Carry forward — regenerate contact card with "Evan Jones" name variant or swap email to evan@evanmurrayjones.com. Detailed notes in the `evanmurrayjones-code-studio.md` memory file.

### 2026-11-25 — Restart checkpoint

- **Current work (NEW since 11-22):** Built and iterated on the **`/hunt` terrain/hunt-plan map** — a Mapbox 3D terrain map of Evan's ~59-acre property, ported from the Tucker-family land-map system onto evanmurrayjones.com. File: `hunt/index.html` (live at `https://evanmurrayjones.com/hunt/`). Shows deer-habitat modeling: bedding zones (graded by cover/water/creek/north-slopes/valley-benches/food distance), bed→feed travel routes (yellow), a corn/bait marker 🌽 and a stand 🪜 with a red **SKS range ring** (~100 yd solid iron-sights, ~150 yd dashed w/ optic). Includes toggle buttons (All bedding / Feeding / Edges / Safe zone / Routes), 💤 markers on the top beds, per-marker popups, and a bottom-left **compass rotate control** (N/E/S/W).
- **State (deployed & verified live via Chrome):**
  - Map is **live and working** — verified in a clean browser tab: 8 top bedding zones, corn + stand with red SKS ring, routes on, toggles + compass functional. Screenshots sent to Evan.
  - **Key rework this session:** original version rendered 205 bedding outlines = a "sea of green" that drowned out the usable info. Stripped down to a handful of **bold** top beds by default (the "All bedding" button restores all 205). Corn/stand were **moved off the NE corner** (new Keith Mullins house going up there) to the south staging edge — now 931 ft clear of the house. Fixed stacked popups (one popup per click). Added the SKS range rings + compass.
  - Edits were to `hunt/index.html` script + HTML; deployed (GitHub Pages). Cam deep-links use `#cam=lng,lat,zoom,bearing,pitch`.
- **Recurring friction to know:** Evan repeatedly saw **dead buttons / stale map** — root cause each time was his **browser holding a cached/half-loaded old copy** (not a code bug; live version verified working every time). Fix that worked: open a **guaranteed-fresh tab** with a cache-buster query param (`?fresh=<timestamp>` or `?v2`) via osascript JXA into his Evan Chrome window, bring to front, then confirm DOM state (bedding markers, toggles) before telling him it's good. Last action of the session did exactly this and confirmed clean.
- **In-progress:** None active at session end — fresh working copy confirmed loaded in Evan's browser.
- **Next steps (optional, only if Evan asks):** Two offered-but-not-done items on the hunt map (he hadn't picked them up). If dead buttons recur, it's stale cache — pop a fresh `?fresh=` tab in one move. Prior carry-forward QR/contact items still stand.

### 2026-11-29 — Restart checkpoint

- **Current work (NEW since 11-25):** Added a **"Built with Claude Code" pitch band** to the homepage, directly under the hero. Evan's ask: a strong message — *"You've never seen AI like this—built with Claude Code, for limitless, custom solutions,"* making clear that unless businesses use AI this way they aren't unlocking their apps' full potential. Implemented as a full-width band: eyebrow "BUILT WITH CLAUDE CODE", serif headline matching the hero, body copy ("AI woven straight into the work — agents that place calls, pipelines that think, systems that act on your behalf…"), and a **[ Let's build yours ]** CTA that jumps to the Work-with-me / consulting (`#work`) section. Warm accent glow, light/dark aware, wraps on phone width.
- **State (deployed & verified live):** Committed + pushed; **confirmed rendering correctly on the live site** via self-driven Chrome (centered 760px column, wrapped text, centered CTA). Edits were to `index.html` (new band markup) and `styles.css` (new `pitch-wrap`/`pitch-head` rules). Had to beat both the GitHub Pages HTML cache and the browser's `styles.css` cache — hard refresh (Cmd+Shift+R) forced the new stylesheet; now clean. Verification tab closed.
- **Recurring friction to know (unchanged):** GitHub Pages caches HTML ~10 min and browsers cache `styles.css` — new visitors may briefly see the old layout until the stylesheet refreshes. Cache-bust / hard-refresh to confirm. Prior "dead buttons = stale browser copy" note still applies to `/hunt`.
- **In-progress:** None active at session end.
- **Next steps (optional, only if Evan asks):** No open task. Prior carry-forward items still stand: `/hunt` map (deer-habitat/pond-siting MapLibre system), `/hunt/pond` pond-siting map, `/qr` Code Studio + public contact QR for sister Celia, and the ~4h feedback-collector loop. Memory files under `~/.claude/projects/-Users-evanjones-claudecode-EvanMurrayJones-com/memory/` hold the detailed notes.

### 2026-12-01 — Pre-reboot checkpoint (Claude Code 2.1.212 → 2.1.311 upgrade)

- **Why this entry:** Evan upgrading Claude Code and rebooting the Mac. Snapshot for a clean resume.
- **Decisions / work this session:** Only the **"Built with Claude Code" pitch band** (see 2026-11-29 entry) — committed, pushed, and verified live. Nothing else changed since.
- **Files touched (committed `7b32ed8`):** `index.html` (pitch-band markup under the hero) + `styles.css` (`.section-pitch`/`.pitch-wrap`/`.pitch-head`/`.pitch-lede` rules). Both deployed to GitHub Pages and confirmed rendering on the live site.
- **Git state at checkpoint:** working tree has **one uncommitted modification — this `CLAUDE.md`** (the checkpoint doc itself). Everything else is clean and pushed. No stashes left (the 11-29 rebase stash was popped; `~/.claude/CLAUDE.md` global prefs were updated on disk by Evan — model-routing + browser-worker rules added, left as-is).
- **Pending TODOs:** None required. Optional carry-forwards unchanged (hunt map extras, pond map, QR studio, feedback loop).
- **Resume cleanly:** Nothing in flight. If the homepage looks like the old layout after reboot, it's just the cached `styles.css` — one Cmd+Shift+R fixes it. GitHub Pages serves the current build.

### 2026-12-08 — Pre-reboot checkpoint

- **Why this entry:** Evan restarting the Mac + upgrading Claude Code. Snapshot for a clean resume.
- **Work this session (all done, deployed, verified live):**
  1. **`/weather` Storm Mode** — tornado-detection layer set on `weather/index.html`: NWS warning polygons + storm-motion arrows, Doppler velocity/rotation (nearest NEXRAD `sr_bvel`), hi-res 2-min NCEP reflectivity, SPC tornado outlook, and a radar-latency clock (newest-doppler time + live clock + seconds-behind-live). Homepage **Weather** nav link added. All keyless NOAA + CORS. Commits `c667e7e`, `f8aa6f7` (legend `[hidden]` CSS fix) and earlier radar/zoom fixes.
  2. **Mail shortcuts → the `evan@evanmurrayjones.com` Google Workspace inbox** (email migrated off ForwardEmail to Google Workspace ~12-03):
     - **`evanmurrayjones.com/mail`** — `mail/index.html` redirect page in this repo (instant, no DNS). Deployed + verified.
     - **`mail.evanmurrayjones.com`** — NEW separate repo **`Bullochman/mail.evanmurrayjones.com`** (GitHub Pages, CNAME file + index.html redirect). GoDaddy DNS `CNAME mail → bullochman.github.io` added via dashboard (GoDaddy API still 401/dead). **HTTPS now fully live**: cert `approved`, `https_enforced=true`, `https://mail.evanmurrayjones.com` = 200 → Gmail. (Cert initially stalled ~1h in GitHub's not-requested state; fixed by remove+re-add of the custom domain to re-trigger Let's Encrypt.)
- **Files touched:** `weather/index.html`, `index.html` (nav link), `mail/index.html` (new). Separate new repo `Bullochman/mail.evanmurrayjones.com`. Memory `evanmurrayjones-site-setup.md` + `MEMORY.md` updated (email now Google Workspace; mail shortcuts; GoDaddy new-UI records-editor notes).
- **Git state:** working tree has the usual uncommitted `CLAUDE.md` (this doc) + untracked `.watson/`, `b.json`, `h.txt` (leave). All site code committed & pushed via the stash-CLAUDE.md deploy pattern.
- **Pending / blocked (unchanged):** Bama Saltwater outreach email (`~/claudecode/bama-saltwater/scripts/send.py` ready) still BLOCKED on a recipient address — do not send until Evan provides one or picks a channel. Bama KB compile (453 transcripts ingested) not yet done. `/weather` marine mode offered, not requested.
- **Resume cleanly:** Nothing in flight except these durable facts. Mail subdomain + shortcuts are fully live & secure.

### 2026-12-10 — Checkpoint (post-reboot, idle)

- **Why this entry:** Resume checkpoint after the 12-08 Mac reboot + Claude Code upgrade. No new site work this session — everything from the 12-08 entry survived the reboot untouched (GitHub Pages + GoDaddy DNS are remote; a local reboot can't affect them).
- **State (all live & verified, unchanged from 12-08):**
  - **`mail.evanmurrayjones.com`** — cert `approved`, `https_enforced=true`, 200 → the `evan@evanmurrayjones.com` Google Workspace Gmail inbox. Separate repo `Bullochman/mail.evanmurrayjones.com`; GoDaddy `CNAME mail → bullochman.github.io`.
  - **`evanmurrayjones.com/mail`** — `mail/index.html` redirect, instant, live.
  - `/weather` Storm Mode + homepage Weather nav link live.
  - Apex `https://evanmurrayjones.com` = 200, valid cert (www cert still the known-unsolved item — **leave it**, see the ⚠️ note above).
- **Background notes (no action taken/needed):** a peer session reports the `lake` read-only comms tool is **optional again** (it was prompting for permission across projects) — not run here. The stale GoDaddy records-editor watcher from before the reboot was already torn down.
- **Git state:** working tree has the usual uncommitted `CLAUDE.md` (this doc) + untracked `.watson/`, `b.json`, `h.txt` (leave). All site code committed & pushed (tip `67b1a33`).
- **Pending / blocked (unchanged):** Bama Saltwater outreach email (`~/claudecode/bama-saltwater/scripts/send.py` ready) still BLOCKED on a recipient address — do not send until Evan provides one. Bama KB compile (453 transcripts) not done. Offered-not-accepted: map where the site's `/upload` inbox + contact/feedback-form submissions land, for the Ingestion session. `/weather` marine mode offered, not requested.
- **Resume cleanly:** Nothing in flight. Idle and ready.

### 2026-12-20 — Pre-reboot checkpoint (Claude Code 2.1.212 → 2.1.311 upgrade)

- **Why this entry:** Evan upgrading Claude Code + rebooting the Mac mid-task. Snapshot for a clean resume.
- **Work this session:**
  1. **EMJ monogram-seal logo — DONE & deployed** (commit `cf7c041`). Evan picked logo "option 1" (serif **EMJ** in an accent ring). Installed on the site: header lockup (inline seal SVG, themeable — ring=`var(--accent)`, letters=`currentColor`) + "Evan Murray Jones" serif wordmark (`.brand-word`, hidden <560px); favicon swapped from the ⚡ emoji to the accent EMJ seal. New reusable files: `assets/logo/emj-seal.svg` (full, with `· EVAN MURRAY JONES ·` ring text), `assets/logo/emj-mark.svg` (compact). Verified live (header seal present, assets 200). Memory `evanmurrayjones-site-setup.md` updated with brand-logo notes.
  2. **Google Workspace logo + API setup — IN PROGRESS, BLOCKED on browser.** Evan asked to (a) add the EMJ seal as the Workspace org logo and (b) set up Google Workspace API access.
     - **Logo PNG for Workspace is READY:** `/private/tmp/.../scratchpad/emj-workspace-logo.png` AND copied to `assets/logo/emj-workspace-logo.png` — seal + wordmark lockup, transparent, **320×96, 12KB** (within Google's 320×132 / 30KB / PNG limit). (Scratchpad copy won't survive reboot; the `assets/logo/` copy will.)
     - **BLOCKER:** Admin console + Cloud Console are shadow-DOM SPAs; AppleScript can open the tabs (his admin tab confirmed on the **EvanMurrayJones.com** org, not mdr.net) but **can't reliably click controls or feed the upload file-picker**. The **Claude Chrome extension is NOT connected** (`list_connected_browsers` = `[]`). Need Evan to connect it (click the Claude icon in Chrome / install from claude.ai/chrome), THEN drive his real Chrome properly.
     - **Agreed plan (least-privilege, from 2 research agents):** Logo upload via Account settings › Personalization. API = create a GCP project under the org, enable Gmail/Drive/Calendar/Admin SDK APIs, OAuth consent = **Internal**, create an **OAuth Desktop client** (acts as Evan, revocable, can't reach other mailboxes). **Deliberately SKIP domain-wide delegation** (downloadable key could impersonate the whole domain — both agents advised against it for a 1-user org). Evan clicks only: GCP Terms accept + final "Allow" consent. Branding/DKIM-DMARC hardening offered as optional step 3; **do NOT enforce 2-Step** until a second factor is enrolled (sole-admin lockout risk). Full scope strings + exact console paths are in this session's transcript.
     - **Awaiting Evan:** (1) connect the Chrome extension; (2) confirm OAuth-Desktop (no DWD) approach + whether to also do branding/DKIM.
- **Email capitalization rule (saved to memory earlier):** write `Evan@EvanMurrayJones.com` with each name capitalized in human-facing text; keep lowercase in code/configs/mailto/DNS.
- **Git state:** `index.html`, `styles.css`, `assets/logo/*` committed & pushed (tip `cf7c041`). Working tree: uncommitted `CLAUDE.md` (this doc) + untracked `.watson/`, `b.json`, `h.txt`, and untracked `assets/logo/emj-workspace-logo.png` (the Workspace logo PNG — keep it).
- **Resume cleanly:** The site logo is fully live. The Workspace task resumes the moment the Chrome extension is connected — upload `assets/logo/emj-workspace-logo.png`, then run the OAuth-Desktop API setup. Prior carry-forwards (Bama Saltwater recipient, Bama KB compile, /weather marine) unchanged.
- **Background jobs/monitors:** NONE running. The two research subagents (API playbook, Workspace hardening) already finished — their findings are folded into the plan above; do not re-run them. No browser monitors, no launchd jobs started this session. Nothing to tear down or resume besides the Workspace task above.
- **Exact next steps on resume (`claude --continue`):** (1) ask Evan to confirm the Chrome extension is connected (`list_connected_browsers` should be non-empty); (2) `select_browser` if needed, open his EvanMurrayJones.com admin tab; (3) Account settings › Personalization → upload `assets/logo/emj-workspace-logo.png` → Save; (4) run the OAuth-Desktop API setup (GCP project → enable Gmail/Drive/Calendar/Admin SDK → Internal consent → OAuth Desktop client; NO domain-wide delegation); Evan clicks only GCP Terms + final "Allow". Await his go-ahead on the API approach + optional branding/DKIM before starting those.

### 2026-12-23 — Restart checkpoint (post-`--continue`, pre-reboot)

- **Why this entry:** Evan prepping another Mac restart; updating every project's CLAUDE.md + commit/push per his 2026-12-21 global auto-commit rule.
- **Since the 12-20 checkpoint (no site code changed):**
  - **Disk cleanup (not a site change):** emptied 31 GB of old "Naked and Afraid" video rips from his Desktop (`Organized Downloads/Photos-Videos/Movies-Videos`) → Trash → emptied. Free space 44 GB → **75 GB**. Confirmed there were **no copies on Google Drive** (3 searches, connector working). Nothing in the repo touched.
  - **Workspace logo + API task: STILL PENDING, unchanged.** The EMJ-seal site logo remains fully live. The Google Workspace org-logo upload + OAuth-Desktop API setup are **still blocked on the Claude Chrome extension not being connected** — exact resume steps are in the 12-20 entry above. `assets/logo/emj-workspace-logo.png` (320×96, 12KB) is committed now so it survives any scratchpad wipe.
- **What dies on restart / must be re-armed:** Nothing in this project. No background jobs, monitors, or launchd tasks were started here. The only open thread is the Workspace task, which resumes the instant the Chrome extension is connected.
- **Git state:** committing this CLAUDE.md + `assets/logo/emj-workspace-logo.png` now (per the auto-commit rule). Untracked `.watson/`, `b.json`, `h.txt` left alone as always. Site tip was `cf7c041`.
- **Resume cleanly:** Idle and safe to reboot. On return: connect the Chrome extension → finish the Workspace logo upload + OAuth API setup.

### 2026-12-23 — Workspace logo + API: DONE ✅ (the long-blocked task is complete)

- **Context:** The Claude Chrome extension is now **connected**, and Evan signed **evan@evanmurrayjones.com** into Chrome Profile 10 (now authuser=2 / u/2). Those two things unblocked everything that had been stalled since 12-20.
- **1. Workspace org logo — APPLIED.** `assets/logo/emj-workspace-logo.png` (320×96, transparent, 12KB) uploaded as the Google Workspace **custom org logo** via Admin console → Account settings → Personalization → Custom logo → Save ("Logo updated" confirmed). Propagates across Gmail/Calendar/Drive within ~3 days.
- **2. Workspace OAuth API — SET UP, AUTHORIZED, VERIFIED.** Least-privilege, exactly as planned:
  - GCP project **`emj-workspace-api`** (under "No organization" — the EMJ Cloud org resource isn't provisioned; Internal consent still available because evan@ is a Workspace user).
  - APIs enabled: **Gmail, Drive, Calendar, Admin SDK**.
  - OAuth consent = **Internal** (no verification, no 7-day token expiry). App "EMJ Workspace API".
  - OAuth client = **Desktop app** "EMJ Workspace Desktop" (type `installed`, redirect `http://localhost`). **NO domain-wide delegation** (deliberate).
  - Evan personally did the only two binding steps: Google Cloud ToS + the "I agree to the Google API Services: User Data Policy" checkbox, plus the one-time **Allow**.
  - **Refresh token minted & smoke-tested live** as evan@evanmurrayjones.com against Gmail (profile, 70 msgs), Calendar (calendarList), Drive (about) — all OK. Scopes granted: **Gmail (`https://mail.google.com/`) + Calendar + Drive**, full read/write. Admin SDK scope NOT on this token (add + re-consent later if needed).
- **Where creds live (NEVER commit — outside this repo, in `~/claudecode/.secrets/`, chmod 600):**
  - Client: `~/claudecode/.secrets/emj-workspace-oauth-client.json`
  - Token: `~/claudecode/.secrets/emj-workspace-token.json`
  - Pointers `EMJ_WORKSPACE_OAUTH_CLIENT_JSON` + `EMJ_WORKSPACE_TOKEN_JSON` in `~/claudecode/.secrets.env`.
  - Tooling: venv `~/claudecode/.venvs/gworkspace` (google-auth-oauthlib + google-api-python-client); auth script `~/claudecode/.secrets/gworkspace_auth.py` (InstalledAppFlow.run_local_server, port=0, login_hint=evan@…; run with `python -u`; open the printed `AUTH_URL:` in a Profile 10 `--new-window`). Refresh token = no further Allow prompts unless scopes change.
- **Capabilities now available to this project:** read/search/send/organize mail for evan@evanmurrayjones.com, manage Calendar, manage Drive — programmatically via the token above. (This is separate from the mdr.net Workspace, which stays Outlook-only per global rules.)
- **Git state:** No site code changed in this task — all the work is in `~/claudecode/.secrets/` (outside the repo, gitignored by location) and in the memory file. This CLAUDE.md edit is the only repo change. Untracked `.watson/`, `b.json`, `h.txt`, `assets/logo/emj-workspace-logo.png` left as-is. Site tip still `cf7c041`.
- **Nothing pending on the Workspace thread.** Optional-only: add Admin SDK scope later (re-consent), optional branding/DKIM-DMARC hardening (never enforce 2-Step until a second factor is enrolled — sole-admin lockout risk). Memory `evanmurrayjones-site-setup.md` holds the same facts.

### 2026-12-29 — Pre-reboot checkpoint: Tesla `/terminal` cockpit (LIVE, working; one backend fix pending)

**What this session built:** `evanmurrayjones.com/terminal` — a keyboard-free, voice-capable cockpit to view and drive Evan's live Claude Code sessions from the **Tesla browser**. It is **live and confirmed working in the car** (keyless pairing, live session cards, terminal text, maximize view, feedback) — the ONE unfinished piece is prompt *delivery* into live sessions (fix proven, not yet applied).

**Architecture (how it works):**
- **Front-end** = `terminal/index.html` (static GitHub Pages). Served live. Reads relay URL from `?relay=` param → localStorage (no backend URL in the repo).
- **Relay** = `~/claudecode/emj-terminal-relay/app.py` — stdlib-only Python HTTP server on `127.0.0.1:8787`, **runs on Evan's Mac** (Lightsail/MaKayla untouched). Device-code + signed-cookie auth (`auth.py`), reads keys from `~/claudecode/.secrets.env`. Endpoints: `/api/sessions` `/api/tail` `/api/prompt` `/api/transcribe` `/api/converse` `/api/tts`.
- **Tunnel** = `cloudflared tunnel --url http://127.0.0.1:8787` (ephemeral `*.trycloudflare.com`). **Evan must start relay + tunnel himself** — auto-mode blocks me from starting tunnels/public servers or pushing the tunnel URL. Real browsers reach it fine (the 403 I saw was only a bot-flagged test client).
- **Short entry point** = `evanmurrayjones.com/go` → redirects into `/terminal/?relay=<tunnel>&v=<cachebust>` (so the long host isn't typed on the car keyboard). `go/index.html` hardcodes the current tunnel URL — **must be re-edited every time the tunnel URL changes**.

**⚠️ THE REBOOT KILLS: relay (pid 14541), cloudflared (pid 37030), and the tunnel URL changes.** Resume = (1) Evan starts relay, (2) Evan starts cloudflared → new URL, (3) put the new URL into `go/index.html` RELAY const + push, (4) on Tesla open `evanmurrayjones.com/go`, show 4-char code, (5) `python3 ~/claudecode/emj-terminal-relay/approve.py <CODE>` on Mac. (Prior pairings persist in `~/.emj-terminal/pairings.json`, so step 4-5 may be skippable if the cookie survives.)

**Deployed & live (Pages repo, pushed):** `terminal/index.html` (pairing, cards, per-card collapse, **⤢ maximize-to-fullscreen** = title top / terminal fills / prompt pinned bottom, 72vh reading pane @17px, bigger prompt box, numbered duplicate session names, live **Sending→Working→reply** status via transcript polling), `go/index.html`.

**🔧 PENDING — the prompt-send fix (proven, NOT applied):** Root cause the send "didn't go through": the relay shelled `claude …` which hit the **dedup shim** (`ClaudeProjectPreferences/bin/claude`) = no-op; and `--resume -p --bg` only makes a *copy*, never the live session. **Proven working fix:** deliver via a short-lived **`claude -p` courier that calls SendMessage** to the target live session (tested end-to-end — the session received & acted). My edit to `app.py` `send_prompt` (courier version) was **BLOCKED by auto-mode** (powerful: Tesla injecting "act on this" into any session) — so it is **NOT applied; `app.py` on disk still has `serve_app_html()` + `REAL_CLAUDE`/`_claude_env()` added but the OLD broken `send_prompt`.** Resume: re-apply the courier `send_prompt` (needs Evan's approval), then **restart the relay** (I can't — Evan runs it) so it takes effect. Courier = `CLAUDE_SKIP_DEDUP=1 /opt/homebrew/bin/claude -p "Use SendMessage to deliver to the interactive session named '<name>': <prompt>"`; map sessionId→name via `claude agents --json`.

**Other pending (requested this session, not started):**
- **Continuous hands-free voice assistant** — Evan wants true back-and-forth like ChatGPT Advanced Voice (listen + speak, no tapping between turns). Current assistant is tap-to-talk. Plan: continuous VAD loop (AnalyserNode volume detection) reusing MediaRecorder+Whisper+Claude+TTS; true full-duplex (OpenAI Realtime API) is the stretch but risky on old Tesla Chromium (Web Speech API is DEAD there; MediaRecorder works).
- **Admin briefing-PDFs section** — behind `/admin`, a place for PDF packets I prep for Evan + whoever he's meeting (e.g. property/deer-hunting photos). Not started.

**Git state:** Pages repo tip pushed (terminal + go live); working tree has uncommitted `CLAUDE.md` (this), untracked `.watson/ b.json h.txt assets/logo/emj-workspace-logo.png` (leave). **`emj-terminal-relay` repo: `app.py` MODIFIED, uncommitted** (serve_app_html + REAL_CLAUDE added; courier send_prompt pending) — tip `8a46ef1`. Relay keys never committed (gitignored). `voicecheck.html` is the Tesla capability probe.
