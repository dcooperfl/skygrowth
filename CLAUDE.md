# Skygrowth: project notes for Claude Code

Skygrowth is a single-file Bluesky analytics web app (`index.html`, vanilla JS/CSS/SVG, no libraries). It is hosted on GitHub Pages and also opened locally. It is in a closed beta. Current version label: see `APP_VERSION` in the file (v0.3.0-beta at handoff).

Rules for working on it: bump `APP_VERSION` for every release that goes live; keep the app working as one file until we deliberately split it; never commit real app passwords or tester data.

## What it does (tabs)
- **Overview:** Recent performance (shapes: over/under/par vs the account's own baseline), "What your data says".
- **Posts:** every post with performance tiers; "What good looks like" benchmark from followed accounts; formats/length/style; timing heatmap.
- **Draft:** draft checker from the user's own history (+ benchmark), hashtag suggestions, post to Bluesky (alt text, content labels, confirmation), save text-only to Bluesky drafts.
- **Audience:** follower growth (rebuilt from follow dates), most engaged people, fan balance.
- **Network:** inner-circle image (Rings/Mosaic/Nested, PNG sized for Bluesky), "You and one account" card, amplifier candidates, peer comparison, common mutuals.
- **More:** blocks, about the data.
- Hashtag filter restricts all post-based analysis to tagged posts (Audience/Network stay account-wide).
- Every section has a "?" help window (`HELP` object) and a Feedback pill.

## Data sources and how it works
- Public AppView `https://public.api.bsky.app/xrpc/`; Constellation (follow dates and blocks); plc.directory; the user's PDS for records.
- Optional app-password sign-in (`createSession`, Bearer JWT, refresh) unlocks view counts, posting and drafts. Views are only visible to a post's author.
- Performance model: baseline = previous W mature posts (24h+); log-scale z with MAD; tiers from z and ratio; reach x resonance verdicts (Breakout, Hidden gem, etc.). Needs 8+ prior posts.
- Benchmark: scout up to 60 active follows (300+ followers), keep top N by median engagement per follower; compare by "lift" (post engagement / that account's median). Cached 12h in localStorage.
- "Fans who followed" = engaged with a post and followed within 48h after it.
- Bluesky image limits: about 1,000,000 bytes, longest side 2000px (`bskyFit`).

## Closed beta machinery
- Allowlist gate: SHA-256 of `skygrowth-beta-v1|<did>` checked against `BETA.hashes`. Gate is OFF while the list is empty. Not real security, only keeps the URL from being shared around. Add `?admin` to the URL to generate hashes.
- Feedback goes to a Google Apps Script web app (`skygrowth-feedback.gs`, deployed "Execute as me, access: Anyone") that appends rows to a Google Sheet tab named `Feedback`. Posted as `text/plain` JSON with the beta key; honeypot field `website`; 30/hour per tester; failed sends queue in localStorage (`skygrowth:fbq`). The page can say "Thanks" even if an unverifiable no-cors send fails, so check the sheet.
- Apps Script gotchas hit before: run `setup` once to create the tab; redeploy with a NEW VERSION after code changes (URL stays the same).

## Known gaps / unverified on real data
- Posting, labeled posts, draft save with labels, benchmark auto-load on real accounts, and trending endpoints were tested only with mocks (the build sandbox could not reach Bluesky).
- `fbSend` could be more honest when the response is opaque.
- The tester handle list is not collected yet.

## Testing approach used so far
Playwright (headless) scripts with mocked Bluesky routes, plus "Example data" mode (button in the app) for UI checks. Desktop and ~390px phone widths. Google Fonts requests fail in sandboxes; ignore that noise.

## Likely next steps (user is considering)
1. Split the single file into modules with a build tool (e.g. Vite), keeping behavior identical, one tab at a time.
2. Decide what needs a backend: accounts, saved history, beta list, feedback.
3. Replace app-password sign-in with Bluesky OAuth for any hosted multi-user version.
4. Host on a platform with server functions plus a managed database (Supabase or similar); GitHub Pages is static only.
5. Privacy: today data stays in the browser. Storing user data needs a privacy policy and deletion path.
