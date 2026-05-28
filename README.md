# canetoad-faq-static

Single-page static preview of the Canetoad FAQ + how-to site. Built for fast iteration and sharing while we work on the full Next.js version.

## Deploy to Vercel (≈2 minutes)

Open Terminal, then:

```bash
# 1. Install the Vercel CLI (skip if you already have it)
npm i -g vercel

# 2. Navigate into this folder
cd "/Users/oscar/Library/Application Support/Claude/local-agent-mode-sessions/112a9f3c-d10b-4f5f-95b8-97c361634fc2/c9f66ef1-f74a-4b9f-b1b1-a435e63182b5/local_710e792d-4b75-4809-a32f-4fad12e85b94/outputs/canetoad-faq-static"

# 3. Deploy (the CLI will prompt for login + project name on first run)
vercel --prod
```

On first run Vercel will:

1. Ask you to log in — pick GitHub, GitLab, Bitbucket, or Email. Opens a browser tab, you confirm, come back to Terminal.
2. Ask which scope to deploy under — pick your personal account.
3. Ask "Link to existing project?" — answer **N** (no, this is a new project).
4. Ask project name — default is `canetoad-faq-static`, hit Enter or rename to `canetoad-faq` if you prefer.
5. Ask "Which directory is your code in?" — default `./` is correct, hit Enter.
6. Override settings? — answer **N**.

After ~30 seconds Vercel prints something like:

```
✅ Production: https://canetoad-faq-static-abc123.vercel.app  [copied to clipboard]
```

That's the URL you share with the canetoad team. Send it via Slack, email, or wherever — it's a public URL, anyone with the link can view.

## Re-deploying after changes

Every time you (or I) edit `index.html`, re-deploy by running:

```bash
vercel --prod
```

…from inside this folder. Takes ~10 seconds.

## What's in the site

Two pages, both deployable as static HTML.

### `/` — the FAQ + how-to hub (`index.html`)
- Hero matching canetoad.ai (Geist, dark navy with purple glow, white body)
- **49 FAQs** across 10 categories. 15 are verified against the live site + privacy policy; the rest are drafts marked with an orange "draft" badge.
- **10 task-based use-case walkthroughs** (stub cards for now; full pages come in the Next.js build).
- **11 YouTube tutorials** with click-to-play inline embedding.
- Footer mirroring canetoad.ai (X / LinkedIn / YouTube social links).

### `/why` — the value-prop page (`why.html`)
- Hero with a screenshot of the live Canetoad company-view scene
- The three problems with reading announcements without Canetoad
- Three product showcases (company view, source reports, data providers) using screenshots from canetoad.ai's CDN
- **Six outcomes** investors / explorers get from Canetoad
- **Three embedded tutorial videos** (click-to-play) as proof
- A **before/after timeline comparison** of the same 9:31am announcement on each workflow
- "When Canetoad earns its keep" list
- CTA
