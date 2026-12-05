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

## Company messaging standard (owner, Nov 30 2026, final and PERMANENT)

- Open Mirror LLC is founded on faith in Jesus Christ. Everyone is welcome, especially people who have never heard of Jesus, who have questions, who doubt or who believe differently.
- Our faith guides how we live, create and serve. It is never a qualification for using our products or working with us. No eligibility tests, no defensive, judgmental or exclusionary religious wording, no lists of what we oppose.
- We keep discretion over what we ourselves create, publish, endorse or accept as commissioned work. Say that plainly when it matters; never as a screen on users or their ideas.
- Christian identity shows in actions, generosity, honesty, integrity and how people are treated, not in repeated declarations.
- CrossHeartPray and TheDJCares stay explicitly Christian ministries with Scripture integrity protected. Every other product explains what it does in simple, natural language. No company philosophy forced into products, no sermons on general-purpose pages.
- Welcoming everyone does not mean endorsing everything. Our faith guides what WE publish, recommend and promote, not who we welcome. Showing historical or cultural material is not endorsing it; keep its context.
- Keep legitimate safety, privacy, legal and employer-independence disclaimers.
- **Keep it simple (owner, Dec 1 2026, permanent):** Open Mirror says once, on its own About, that it is an independent, Christian-owned company and everyone is welcome. Nothing more on faith anywhere else except CrossHeartPray and TheDJCares. No belief qualifications ("you don't have to share our faith"), no invitations to discuss Jesus, no repeated faith statements, no St. Louis in heroes, metadata or marketing (location only in legal/company details or where the product is about the place), no AI-sounding or corporate wording. Products say what they do.
- Never reintroduce: "Christian-owned" as a qualifier; "ideas that support or are consistent with our Christian faith"; "never contradict Scripture / mock Jesus / blasphemy" as a test for users or their ideas. Full standard: docs/strategy/COMPANY-PRINCIPLES.md on the owner's computer.

## Independence and IP (owner, Dec 5 2026, permanent)

Open Mirror is built on the owner's personal equipment, accounts and time, and operates independently of any employer.

- Never use, request or reference any employer's code, data, documents, designs, screenshots, systems, credentials, workflows, contacts or branding. Never imply an affiliation or use an employer as a credential.
- No features in excluded markets: data center operations, enterprise asset management or maintenance, industrial distribution or procurement, electrical or telecom infrastructure, enterprise physical security, commercial safety equipment, supply chain or logistics, industrial sourcing, B2B commerce platforms.
- Classify every new product or material feature before writing code: GREEN (consumer, family, faith, recreation, creativity, education), AMBER (business tools, storefronts, affiliate commerce, business automation, professional services: hold for the owner's explicit approval after review), RED (overlaps an employer's business or uses its resources: do not build). Rewording a feature does not change what it does.
- No new pricing, checkout, subscriptions, affiliate links, seller onboarding, paid services or sales outreach without the owner's explicit approval after legal and employment review.
- Record the source, license and date for any outside material; summarize in original words. Never copy another company's code, branding, distinctive designs or content.
- Private strategy, legal and employment notes stay out of this repository.
