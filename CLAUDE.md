@AGENTS.md

# WatchedNotWatched (watchednotwatched.com)
Personal watch list for movies and TV: search, mark Watched or Want to Watch, add your take, keep going. Local-first, no accounts. Secular. Accent: **#22D3EE**.
- Wordmark renders as Watched + cyan "✓" + NotWatched + cyan ".com" (the ✓ is the brand mark). Shared OpenMirror chrome keeps the plain "WatchedNotWatched.com" string.

## Open Mirror family rules
- **Messaging (owner, 2026-11-24):** WatchedNotWatched is for finding and tracking movies, shows and books, in its own voice. No plugs for other Open Mirror sites (the ReadNotRead "readiness shelf" link to PleaseBeReady was removed) and no preparedness copy. About keeps one line saying it is an Open Mirror LLC project. Full rules: the hub repo's `docs/MESSAGING.md`.
- One of 11 Open Mirror LLC sites (hub: openmirrorllc.com, repo djvaughn22/open-mirror). Baseline tag: `mvp-1`.
- **Design:** flat + cool. bg `#0b1220`, surface `#141d2e`, border `#26324c`, text `#e8edf5`, muted `#94a3b8`. No glass, no gradients, **no red**.
- **Shared chrome is SYNCED, not owned here:** `OpenMirrorNav.tsx`, `OpenMirrorFooter.tsx`, `OpenMirrorTheme.tsx` in the app folder are copies from the hub repo `packages/openmirror-ui/`. NEVER edit them here — edit in the hub, run its `scripts/sync-ui.sh`, then rebuild/commit each satellite.
- Nav + footer mount in `layout.tsx`. Footer = three centered lines: `OpenMirrorLLC.com · About · ✝️ ❤️ 🙏` (the icons ARE the CrossHeartPray link — no word), `Contact · Disclaimer` (anchors into this site's own `/about#contact` / `/about#disclaimer` sections), then the plain line `© 2026 Open Mirror LLC, a small independent company.`
- ☀️/🌙 family toggle (`om-theme`) lives in the bar; pages that compute JS colors follow the `om-theme` window event.
- **Copy style:** DJ's words. Short, plain, human. Never wordy or AI-sounding.
- **Deploys:** push to `main` = production deploy (Vercel). Batch related edits into one commit.

## Company principles (owner, Nov 30 2026, permanent)

- Jesus Christ comes first. Open Mirror LLC is Christian-owned. Everyone is welcome, regardless of their beliefs.
- Welcome ideas, projects and business opportunities that support or do not contradict our Christian faith; products need not be explicitly Christian.
- Never knowingly create or promote content that contradicts Scripture, mocks Jesus Christ or promotes blasphemy.
- Express faith naturally: no repetitive religious branding, defensive language or corporate filler.
- The full company position lives on openmirrorllc.com (About, Work with us, contact). Do not paste it onto product sites: each page says what the product does first and names Open Mirror LLC quietly and accurately.
