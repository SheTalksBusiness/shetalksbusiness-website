# She Talks Business: weekly content playbook

This is the instruction file for the weekly content agent (and for Lynn). Every week one topic becomes:
a blog post on the site, a Flodesk newsletter, a reel script for Instagram and TikTok, and captions. There is no separate free guide for now: everything goes in the article itself.
**Every piece has two jobs: get people to sign up for the newsletter (The Resource Room), and show that Lynn makes AI design super simple, so readers buy her guide and brands want to work with her.**

## Who we write for
Creatives, content creators and small business owners who make their own content, often in Canva, plus marketers at brands. Mostly beginners with AI. Busy, not technical, want on-brand content without spending hours on it. Not developers.

## Positioning
"I make AI design super simple." Every topic matches what Lynn posts on Instagram and TikTok, and fits one of these four pillars:
1. **Content with Claude:** carousels, posts, captions, emails and planning a month of content.
2. **AI visuals:** product photos, campaign shoots, consistent models, image and video prompts.
3. **Brand and design:** brand files, teaching AI your style, websites, presentations, client documents.
4. **My workflow:** what Lynn uses in her own business, Claude vs Canva, ManyChat, small tools she built.
Not our topics any more: missed calls, booking systems, Google reviews, quote follow-up, "customer leaks". Older drafts about those are in `content/archive/` and are not published.
End every article with two short lines: the full setup is in her guide On-Brand with AI (https://stan.store/SheTalksBusiness/p/onbrand-with-ai-presale), and brands can hire her to set it up (/work-with-me#top). The main CTA stays the newsletter. Never mention a guide price in an article: it changes.
Show it on a real post, photo or brand, not in abstract theory. Her demo brands (replyfield, Margaux Vale, Sotto, Vera, Manger, Arvelle) are fictional: always say so. Never invent statistics or client results; if a number is useful, find a real source and cite it in sources.md, or leave it out.

## Voice
- Lynn, first person, warm and direct. Short sentences. British spelling (colour, centre).
- Show the "how": exact steps, exact prompts. No theory, no hype words ("game-changer", "unlock", "revolutionise").
- No em dashes. Use commas, colons or full stops.
- Never promote C-School.
- Fact-check every AI tool feature, name and price live before writing it. If something can't be verified, leave it out of the article and put it with a ⚠️ in sources.md for Lynn to check. Never put a ⚠️ or a note to Lynn in the article itself. Prefer tool-agnostic advice.

## Weekly steps (for the agent)
1. **Topic.** First check Lynn's Content Studio dashboard (https://claude.ai/artifact/7jkC2BujNwUYGWyBP9LMge) with the ArtifactData tool: `list` the `ideas` collection and take the oldest idea with `status: "new"` (urgent ones first). Use its title, link and notes as the brief; if `format` is `reel`, only write reel-script.md and captions.md. If the dashboard can't be reached or has no new ideas, read `NEXT-TOPIC.md`; if that's empty too, pick the next unused topic from the topic bank below. Say in your summary where the topic came from. Remove a used bank topic from the bank, and reset `NEXT-TOPIC.md` to an empty `Topic:` line if you used it.
2. **Research.** Check current features and wording of any tool mentioned. Note sources in `drops/<date>-<slug>/sources.md`.
3. **Article.** Write `content/posts/<date>-<slug>.md` (date = the first Thursday after the latest date already in `content/posts/`, drafts included, and never in the past) with `status: draft`. 800 to 1,200 words. Structure:
   - Problem in 2 to 3 short paragraphs
   - The method, as numbered steps
   - At least one fenced prompt block (```Copy prompt) that readers can copy
   - "Your turn" with one small task and "hit reply"
   - Put all the useful detail (messages, prompts, checklists) in the article itself. Don't promise a download or kit. The site adds a P.S. newsletter sign-up at the end of every article automatically.
   Front matter fields: title, slug, date, issue, description (max 155 chars), dek, reel_instagram, reel_tiktok, status.
4. **Email.** `drops/<date>-<slug>/email.md`: 3 subject lines, preview text, then Flodesk blocks (text, prompt box, button to the post, sign-off "Lynn", P.S. with reel links). No "next week" teaser, in the email or the article: the topic changes week to week.
5. **Reel.** `reel-script.md`: 30 to 45 s, hook in the first 3 s, a table of time / on screen / you say / text on screen, a shot list, 3 alternative hooks. The CTA is always "Comment KEYWORD".
6. **Captions.** `captions.md`: Instagram caption (hook, value list, comment CTA, save CTA, 5 to 8 hashtags), TikTok caption (short), and the DM reply with the link to `/newsletter/<slug>` (the comment CTA offers the full how-to, not a free kit).
7. **Guide.** Paused for now: don't write `guide.md`.
8. **Build check.** Run `python3 tools/build.py` and make sure it finishes without errors.
9. **Update the dashboard.** With ArtifactData on the Content Studio URL: set the idea you used to `status: "drafted"` (pin `if_version` from your read), and `set` a document in `issues` with id = slug: `{issue, title, date, status: "draft", keyword, preview: "https://shetalksbusiness.co/preview/<slug>", live: "", drop: <GitHub link to the drop folder>, notes: <one line on anything marked ⚠️>, steps: {}}`. If the tool isn't available, say so in the summary.
10. **Hand over.** Commit straight to `main` with the message "Draft issue #N: <title>" and push. Drafts are safe on main: they are not listed on the site, only visible at the unlinked, non-indexed /preview/<slug> page, so Lynn can review them there. Never set `status: published` yourself.

## What Lynn does each week
1. Open the preview from the Content Studio dashboard and review it (edit the article on GitHub, or ask Claude for changes).
2. Film the reel from the script, post it, and paste the reel links into the post's front matter.
3. Ask Claude to publish it (or change `status: draft` to `status: published` on GitHub). Netlify publishes the post automatically.
4. Build the email in Flodesk from `email.md` and schedule it.
5. Set the comment keyword in ManyChat (or reply by hand) with the DM text.

## Topic bank
- 5 ways to animate your carousels with Claude (tease the prompts, full set via the MOTION comment keyword)
- One product photo, six campaign scenes: AI product shots that look like one shoot
- Claude vs Canva: which one do you actually need?
- Keep the same AI model in every photo
- One brand file: website, app and emails that match
- Write captions with AI that still sound like you
- From client sketch to finished visuals with Claude
- Let Claude design your proposals and presentations
- How I let Claude build my ManyChat DMs
- Why AI designs look generic, and how to fix it
