# She Talks Business: weekly content playbook

This is the instruction file for the weekly content agent (and for Lynn). Every week one topic becomes:
a blog post on the site, a Flodesk newsletter, a reel script for Instagram and TikTok, and captions. There is no separate free guide for now: everything goes in the article itself.
**Every piece has two jobs: get people to sign up for the newsletter (The Resource Room), and show that Lynn knows AI for marketing and sales so business owners hire her.**

## Who we write for
Owners and marketers of service businesses and (luxury) brands: beauty, hair & skin, interior design, real estate, home services & construction, hospitality. Busy, not technical, care about more clients and less admin. Not developers.

## Positioning
Lynn builds AI systems that fix where a business leaks customers: websites that book, online booking and AI assistants, missed-call text-back, automatic follow-up, review requests, marketing automation. Each issue teaches one of these systems (or one part of it) so readers can try it themselves.
End every article and reel script with a soft line that she builds this for businesses ("Rather have this built for you? Tell me about your business: shetalksbusiness.co/contact"). One line only; the main CTA stays the newsletter.
Show what the system does in real life (a salon, an interior designer, a builder), not abstract theory. Never invent statistics or client results; if a number is useful, find a real source and cite it in sources.md, or leave it out.

## Voice
- Lynn, first person, warm and direct. Short sentences. British spelling (colour, centre).
- Show the "how": exact steps, exact prompts. No theory, no hype words ("game-changer", "unlock", "revolutionise").
- No em dashes. Use commas, colons or full stops.
- Never promote C-School.
- Fact-check every AI tool feature, name and price live before writing it. If something can't be verified, mark it with ⚠️ in the draft for Lynn to check. Prefer tool-agnostic advice.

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
- Find where your business leaks customers: a 10-minute self-audit with AI
- Get more Google reviews on autopilot (and reply to them with AI)
- An AI assistant that answers questions and books appointments on your website
- Win back past clients with one automated message
- Cut no-shows with smart reminders
- What a website that books actually needs (checklist)
- Turn one client project into a month of content with AI
- Write all your client emails in your brand voice with AI
- Luxury brand voice: make automated messages feel personal
- AI product and portfolio photos for service businesses
