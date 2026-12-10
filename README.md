# Daily Image Posts + Email + Buffer

> **Start with [CLAUDE.md](CLAUDE.md).** It maps where every posting stream lives
> (most posting now runs from `tarisha-starr/serw-podcast-autopost`, Buffer and Notion)
> and how to check what is actually going out.

A content kit and daily automation pipeline for emotionally resonant image posts
targeting women over 40 around desire, intimacy, body, and midlife.

The image stops the scroll. The hook makes her feel caught.

## Contents

- `content/image-posts.md` — ready-to-use image prompts paired with hooks
- `content/hooks.md` — reusable hook bank by theme
- `content/formula.md` — the pain-hook + emotional-truth formula
- `content/posts.json` — structured data: hook, caption, question, hashtags, image path
- `images/` — actual post images, named `image-1.jpg` … `image-28.jpg`
- `automation/scheduler.py` — picks today's post deterministically by date
- `automation/daily_email.py` — sends today's brief via SMTP
- `automation/buffer_push.py` — legacy, unused. Posts direct to the Buffer API.
  No workflow calls it; publishing goes through Zapier now.
- `automation/fetch_outliers.py` — pulls outlier videos from the YouTube Data API into `content/outliers.csv` (used by the `find-outliers` Level 1 skill)
- `.github/workflows/daily-email.yml` — runs both jobs daily on cron

## Automations

Two layers, built differently on purpose.

**Deterministic pipeline — Python + GitHub Actions.** Date-based rotation,
Zapier pushes, daily emails, image generation. No judgement needed. This is
everything in `automation/*.py` and `.github/workflows/`.

**Judgement work — Claude Skills** in `.claude/skills/`. These need the
connectors (Gmail, Notion, Zoom, Xero, Drive), and **connectors live inside
Claude, not inside GitHub Actions**. A cron job on GitHub can't read the
inbox or a Zoom transcript, so these run as skills instead.

| Skill | Does | Uses |
|---|---|---|
| `/brand-check` | Checks copy against the style guide before it ships | repo |
| `/repurpose-episode` | One recording into 20+ content drafts | Zoom, repo |
| `/call-to-actions` | Transcript into decisions, promises, next steps | Zoom, Notion |
| `/customer-voice` | Mines buyer language for sales copy and FAQs | Zoom, Gmail, Notion |
| `/inbox-triage` | Finds what actually needs a reply, drafts them | Gmail, Notion |
| `/testimonial-organizer` | Social proof sorted by objection and buyer | repo, Gmail, Zoom |
| `/money-brief` | Cash, unpaid invoices, reconciliation exceptions | Xero, Gmail |

See `AUTOMATION-AUDIT.md` for why these seven and not the other 43.

### Brand check

```bash
python3 automation/brand_check.py                    # all content
python3 automation/brand_check.py --text "some copy" # one string
python3 automation/brand_check.py --warn-only        # report, don't fail
```

Catches em-dashes, curly quotes, US spellings, uncontracted forms and banned
phrases from `content/style_guide.md`. Runs in CI on every content change.

It deliberately skips `content/testimonials.json`. Those are real women's own
words and never get restyled.

## Quick start

```bash
cd automation
cp .env.example .env       # fill in SMTP + Zapier webhook
pip install -r requirements.txt
python daily_email.py      # send today's email
python zapier_push.py      # send today's post to the Zapier Catch Hook
```

## Daily automation

The GitHub Action runs every day at 13:00 UTC. There are two jobs:

1. **send-email** — always runs. Emails today's brief (hook, caption,
   question, hashtags, visual prompt) to whoever is listed in `EMAIL_TO`.
2. **push-to-zapier** — runs only when the repository variable
   `ZAPIER_ENABLED` is set to `true`. POSTs today's post as JSON to the
   Zapier Catch Hook. What happens next is decided inside the Zap: it can
   publish straight to Instagram or Facebook, or hand off to Buffer. The
   repo doesn't know and doesn't need to.

### Required GitHub secrets

| Secret | Used by | Notes |
|---|---|---|
| `SMTP_HOST` | email | e.g. `smtp.gmail.com` |
| `SMTP_PORT` | email | e.g. `587` |
| `SMTP_USER` | email | full address |
| `SMTP_PASS` | email | Gmail app password (16 chars) |
| `EMAIL_FROM` | email | `Daily Posts <you@gmail.com>` |
| `EMAIL_TO` | email | comma-separated recipients |
| `ZAPIER_WEBHOOK_URL` | zapier | the Catch Hook URL from your Zap |
| `BUFFER_ACCESS_TOKEN` | legacy | only for the unused buffer_push.py |
| `BUFFER_PROFILE_IDS` | legacy | only for the unused buffer_push.py |

### Required GitHub variables

| Variable | Used by | Notes |
|---|---|---|
| `ZAPIER_ENABLED` | workflow gate | set to `true` to enable the Zapier push |
| `IMAGE_RAW_BASE` | zapier | e.g. `https://raw.githubusercontent.com/tarisha-starr/GitHub-folder/main` |

## Adding the images

Drop the 28 images into `images/` named `image-1.jpg` through `image-28.jpg`,
matching the `image` field in `content/posts.json`. See `images/README.md`
for the full mapping. PNGs work too — just update the `image` field in
`content/posts.json` to match the extension.

The Zapier payload references each image by its public GitHub raw URL, so the
images must be committed to `main` for the publishing step to fetch them.

## Notion

The same content is mirrored to Notion under
**Social Media → Daily Image Posts + Email Automation** as a content
calendar so you can plan, edit, and check off posts as they go live.

## Brave question cards (Mon, Wed, Fri), two versions

Each card shows only the question and the website. Two versions post on
the same days, each as its own webhook call with a `brand` field so the
Zap can send it to the right account:

| brand | questions | cards | look |
|---|---|---|---|
| `serw` | `content/brave_questions.json` (40, for women) | `images/questions/serw/` | burgundy, navy, gold; SEXUALEMPOWERMENTFORWOMEN.COM footer bar |
| `couples` | `content/couples_questions.json` (40, for couples) | `images/questions/couples/` | Couples Therapy palette (charcoal, gold, cream); couplestherapy.co.nz |

- Re-render after editing either JSON: `node automation/render_question_cards.js`
  (or `BRAND=couples node ...` for one version).
- `automation/zapier_push_question.py` picks the card for today in NZ time.
  It posts only on Monday, Wednesday and Friday, starting on
  `QUESTIONS_LAUNCH_DATE` (default 2026-11-16), and stops after card 40.
- `.github/workflows/question-cards.yml` runs it at about 7:37am NZ.
- Optional repo variable `QUESTION_BRANDS` (default `serw,couples`) limits
  which versions post.

To switch it on, set `QUESTIONS_ENABLED=true` (alongside the existing
`ZAPIER_ENABLED=true`). In the Zap, route `post_type: "question"` by
`brand`: `serw` to the Sexual Empowerment for Women accounts, `couples`
to Couples Therapy accounts.

### Weekly reels (Sunday), one per brand

Every Sunday each brand gets a 9:16 reel recapping that week's three
question cards: a title card, the three questions (question and website
only, each scene a different colour), then an end card asking people to
comment 1, 2 or 3. 14 reels per brand (the last is a single-question
finale), posting from the Sunday after `QUESTIONS_LAUNCH_DATE`.

| brand | series | reels | colours |
|---|---|---|---|
| `serw` | The Second Awakening: rewild your sexuality after 40 | `videos/awakening/` | navy, burgundy, cream, deep wine |
| `couples` | Three questions to ask each other | `videos/couples/` | Couples Therapy palette: charcoal frame, cream, gold, dark gold; couplestherapy.co.nz |

- `content/second_awakening_reels.json` and `content/couples_reels.json`:
  which questions each reel uses, plus its caption
- `automation/render_weekly_reels.js`: re-render after editing questions
  (`SERIES=couples node automation/render_weekly_reels.js` for one series).
  Reels are about 23 seconds with a silent audio track, so add music in
  the app if you want it.
- `automation/zapier_push_reel.py` + `.github/workflows/awakening-reel.yml`:
  one webhook call per brand with `post_type: "reel"`, `brand` and
  `video_url`, at about 11:23am NZ on Sundays

They use the same `QUESTIONS_ENABLED` switch and `QUESTION_BRANDS` setting
as the cards.
Every reel carries `"approved": false` until Tarisha approves it; the push
script skips any reel that is not approved.
