# Handoff context — canetoad-faqs static site

Paste this whole file into Codex (or share it as a file) at the start of any session that needs to pick up where we left off.

---

## What this is

A static-HTML companion site to canetoad.ai. Two pages:

- `/` — FAQ + How-to hub. 51 questions across 10 categories, a use-case card grid, a tutorial gallery with click-to-play YouTube embeds.
- `/why` — value-prop "Why Canetoad" page. Hero + problem framing + 4 product showcases + 6 outcomes + featured-workflows gallery + before/after timeline + 3 real-world case studies (Alex Hewlett's Savannah Nickel discovery, aircore sampling bias, 5 GB GeoTIFFs in 20 s) + CTA.

## Live URL

**Production:** <https://canetoad-faq-s.vercel.app>

Aliased on the project `canetoad-faq-s` under the Vercel team `oscars-projects-93d639f0`.

Dashboard: <https://vercel.com/oscars-projects-93d639f0/canetoad-faq-s>

## Where the files live

**On Oscar's Mac:** `/Users/oscar/Canetoad/Canetoad-FAQs/`

```
Canetoad-FAQs/
├── index.html      (FAQ + use-case + tutorials + footer)
├── why.html        (the value-prop page)
├── vercel.json     (basic security headers + cleanUrls)
├── README.md       (deploy instructions)
├── .gitignore      (vercel-generated)
└── .vercel/        (project link, do not delete)
```

**Not in a git repo yet. Not on gpubox.** If you (Codex on gpubox) want to edit the files, scp them over first — see *How to deploy* below.

## Tech stack

- Pure static HTML. No framework, no build step. Vanilla CSS + vanilla JS.
- Fonts: Geist via Google Fonts CDN.
- Images: hot-linked from `canetoad.ai` (`/company_view.png`, `/reports.png`, `/provider-cloud.png`, `/documents.png`) and `i.ytimg.com` for video thumbnails.
- Hosting: Vercel (linked project, free tier).
- The future Next.js + Tailwind scaffold is on the backlog — not started.

## How to deploy

From `~/Canetoad/Canetoad-FAQs/` **on Mac**, in any local shell:

```bash
vercel --prod
```

The `.vercel/` folder links this directory to the existing Vercel project, so there are no setup prompts. Builds in ~6 seconds.

URL stays `canetoad-faq-s.vercel.app` on every redeploy; Vercel just bumps the underlying production deployment.

## Content state

### FAQ (`/`)

51 questions across 10 categories: General, Announcements, 3D & visualisation, Sharing & export, Data sources, API & pipelines, Pricing, Enterprise, Privacy & security.

- **15 verified** (`verified: true` in `window.FAQ`) — quoted verbatim from canetoad.ai's homepage FAQ + privacy policy + the recent LinkedIn announcement about Australia-wide gov data coverage.
- **36 drafts** — best-guess answers, each flagged with an orange "draft" badge next to the question. These need a 5-min review from the canetoad team before going public.

The riskiest drafts cluster in API & pipelines (the API + webhooks roadmap), Enterprise (SSO providers, support SLA, self-hosting), and the more specific pricing questions.

### Use cases (`/`)

10 task-based cards (not persona-based — Oscar pushed back hard on persona breakdown). Topics: Announcements, Diligence, Exploration, Upload, Pre-publish, Share & export, Watchlists, Getting started.

Each card is a stub with title + paragraph + ~3 numbered steps. Per-task walkthrough pages are NOT built yet.

### Tutorials (`/`)

All 11 videos from @canetoadai are listed in three groups (Getting started / Worked examples / Product updates) with click-to-play inline embeds.

### Why (`/why`)

- 4 product screenshots from canetoad.ai's CDN (company_view, reports, provider-cloud, documents)
- 6-card featured-visualisations gallery using `maxresdefault.jpg` YouTube thumbnails
- 2 inline case-study videos (Savannah Nickel + 5 GB GeoTIFF)
- All 3 case studies are documented from the canetoad team's LinkedIn

## Outstanding work

1. **Next.js + Tailwind scaffold.** Replace static HTML with a proper repo: content in JSON/MDX, components, routing. Bump tasks 3 + 6 from the parent project.
2. **Fill out the 36 draft FAQs.** Currently best-guess. The team needs to confirm or rewrite each.
3. **Write the 10 full use-case walkthrough pages.** Each card on `/` should link to a dedicated `/use-cases/[slug]` page with screenshots, embedded video, full step-by-step.
4. **Find Alex's pegmatite/Chinese-tenement story.** Oscar mentioned it but I couldn't locate the LinkedIn post — currently using the Savannah Nickel story as the closest documented case. Swap if/when found.
5. **Replace YouTube-thumbnail gallery with real product screenshots** if higher-quality renders are available.
6. **Link from canetoad.ai itself** — e.g. add a footer link or set up `faqs.canetoad.ai` as a subdomain pointing at the Vercel project.

## Design notes (for matching canetoad.ai)

- Font: `Geist` 400/500/600/700/800 + `Geist Mono` 400/500 via Google Fonts.
- Body: white (`#ffffff`), text `rgb(2, 8, 23)` (slate-950).
- Hero/footer/CTA blocks: `rgb(2, 8, 23)` background with subtle grid + purple radial glow (`rgba(127, 86, 217, 0.35)`).
- Muted text on light: `rgb(100, 116, 139)` (slate-500). On dark: `rgb(148, 163, 184)` (slate-400).
- Container max-width: 1280px.
- Wordmark: "CANETOAD" italic 800-weight, letter-spacing `-0.02em`.

## If you want to work from gpubox (Codex over SSH)

Two steps to mirror the files to gpubox:

```bash
# from Mac terminal (NOT gpubox)
scp -r ~/Canetoad/Canetoad-FAQs/ gpubox:~/Canetoad-FAQs/
```

Then on gpubox:

```bash
cd ~/Canetoad-FAQs
# install vercel CLI on gpubox if not already
npm i -g vercel  # or sudo, depending on your node setup
# auth (one-off)
vercel login  # follow the device-code URL it prints
# deploy
vercel --prod
```

**But:** since the canonical source is on Mac, every edit on gpubox needs to be `rsync`-ed back to Mac to keep them in sync. Two-way sync is painful.

The cleaner long-term setup is to push this to a GitHub repo and link the repo to Vercel — then any push from anywhere auto-deploys. That's on the to-do list but not done yet.

## Cross-links

- Live site: <https://canetoad-faq-s.vercel.app>
- Vercel dashboard: <https://vercel.com/oscars-projects-93d639f0/canetoad-faq-s>
- canetoad.ai homepage (design + content source of truth): <https://www.canetoad.ai/>
- Canetoad LinkedIn (case-study source): <https://www.linkedin.com/company/canetoad/>
- @canetoadai YouTube channel: <https://www.youtube.com/@canetoadai>
- Canetoad privacy policy: <https://www.canetoad.ai/legal/privacy-policy>
