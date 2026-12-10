# Tarisha's social media: read this first

This repo is only one of several places where posting happens. Before you say
anything about what is posting, what is missing or what to make next, use this
map. Keep it up to date: when you add, move or retire a posting stream anywhere,
update this file and the copy in `serw-podcast-autopost/CLAUDE.md` in the same
piece of work.

## Two brands

| Brand | Who it's for | Website | Facebook | Instagram |
|---|---|---|---|---|
| **Sexual Empowerment for Women (SERW)**, also "A Radiant Woman" in Notion | women over 40 | sexualempowermentforwomen.com | SERW page (Radiant Women Club) + group | @tarishatourok |
| **Couples Therapy** (Couples Therapy & Retreats) | couples, both partners | couplestherapy.co.nz, tarisha@couplestherapy.co.nz | facebook.com/CouplesTherapyandRetreats | @couples_therapy_retreats (created 8 Dec 2026). Couples posts switch to it automatically once the `COUPLES_IG_ACCESS_TOKEN` and `COUPLES_IG_USER_ID` secrets are set in serw-podcast-autopost; until then they go to @tarishatourok |

**"The Love Adventure" is retired. Never use that name or theloveadventure.com
again.** Everything couples is "Couples Therapy" and couplestherapy.co.nz. Couples visuals use
the couplestherapy.co.nz palette: charcoal #1A1B1D, gold #B8945A, dark gold #8A6A34, cream #F5EFE3,
ivory #FBF7EE, soft panel #F6F4F1; Marcellus headings, Lora body. Never the old pine and terracotta.

## Where posting actually runs

1. **`tarisha-starr/serw-podcast-autopost`: the main engine.** Queues in `data/*.json`,
   posted by GitHub Actions to the Facebook pages and Instagram directly, and through
   Buffer to LinkedIn and TikTok. Daily SERW reels (`clips.json`), SERW blog excerpts,
   couples reels / blog excerpts / reflections / infographics / blog cards.
   `python3 tools/posting_status.py` shows what's left in each queue, when it runs out,
   and captions that open the same way.
2. **Buffer** (organisation "My Organization"; channels: tarishatourok Instagram,
   LinkedIn profile, TikTok). Reachable through the Zapier connector: Buffer
   "New Sent Item" (`buffer_new_sent_item`) per channel shows what actually went out,
   including Instagram posts made outside Buffer.
2a. **Zapier direct posting (one-off posts, 9 Dec 2026).** The Zapier connector's
   "Instagram for Business" (Publish Photo(s), up to 10 images as a carousel) reaches
   @couples_therapy_retreats ("Couples Therapy & Retreats") and @tarishatourok; its
   "Facebook Pages" (Create Page Post, up to 10 photos) reaches the Couples Therapy &
   Retreats New Zealand page and the SERW page. Images go in as public URLs (raw GitHub
   links pinned to a commit work). First used for the cycle carousel in `content/carousel/`.
3. **Notion: where Tarisha approves.** "A Radiant Woman / Social Media" (Master Posting
   Calendar database, SERW "... to review" pages) and "Couples Therapy / Social Media"
   (couples "... to review" pages). Only rows she has approved go into the queues.
4. **This repo (`GitHub-folder`)**: older streams. The journal, infographic and 1pm
   image/testimonial workflows were switched off on 3 Nov 2026 and their content is used
   up; the book/practice stream ran out on 15 Oct. The brave question cards (SERW + couples,
   Mon/Wed/Fri) and the Sunday reels are built but switched off (`QUESTIONS_ENABLED`).
   Also: website design files (`site/`) and the website-build skill.
5. **YouTube**: Shorts scheduled from `serw-podcast-autopost` (`schedule-shorts.yml`).

## When Tarisha asks "what's posting" or "how are we doing"

Check the **live feeds first**, then the plans. In this order:

1. **What actually went out** in the last 7 days, per account: Buffer sent items for
   Instagram, TikTok and LinkedIn (Zapier, Buffer). For Facebook, the two pages if a
   tool can reach them; if not, say plainly that Facebook wasn't checked.
   Count posts per day per brand, and look for repeats (same caption or same image twice).
2. **What's queued**: `python3 tools/posting_status.py` in serw-podcast-autopost, plus any
   failed items in the Buffer queue (Buffer "New Queue Item", status `error`).
3. **What's waiting on her**: Notion "... to review" pages with unticked items, and the
   date each brand's approved content runs out.
4. Only then this repo's workflows.

Never report from one source alone. Give her links for everything she needs to review.

## Content rules

- **Everything is approved by Tarisha before it posts.** Queues carry an `approved` flag (or only
  hold approved items); scripts skip anything not approved. New content goes to a Notion
  "... to review" page first, e.g. "Couples question cards to review (40)"
  https://app.notion.com/p/43059128143081578acae4d3589a7435
- Goal: at least 2 posts a day per brand, sometimes 3, with plenty of reels.
- **Nothing reposts word for word.** A repeat gets a new opening line, a new question
  or a new card. Check `posting_status.py` for captions that open the same way.
- The same reel shouldn't go to both brands' accounts with the same caption.
- TikTok carries both brands (Tarisha, 8 Dec 2026): SERW reels from `clips.json` and new couples
  reels from `couples_reel.json`, through Buffer. Couples reels that are also in the SERW
  rotation stay off TikTok, so nothing goes out twice there. Couples reels go to @couples_therapy_retreats on Instagram too (Tarisha, 10 Dec 2026): all approved reels in `couples_reel.json`, including ones in the SERW rotation (they carry the couples caption there), one a day in queue order, in their own lane separate from the Facebook page (`ig_reel_lane` in `src/post_couples.py`).
- Couples carousels, cards and slides: the bottom line of every slide is the website only, `couplestherapy.co.nz` (a slide number may sit beside it). Never "Tarisha · Sex & Relationship Therapist" or a section label there.
- Voice: `content/style_guide.md`. No dashes, contractions, UK/NZ spelling, and never
  the word "real".
