# Carousels and social posts

`create_carousel` makes a 3 to 10 slide Instagram/LinkedIn carousel. `create_social_post` makes one image. Both come with a caption and hashtags. Writegarden writes the copy in the **workspace's own language and market**, whatever language the brief is in, so a brief written in English for a Portuguese site comes back in Portuguese.

**Two engines; the tool descriptions say which one you have.** Where Writegarden has Higgsfield switched on, Higgsfield draws every slide (and every post) as an AI image: one AI image per slide from the plan's monthly AI images, on top of the creative itself. Elsewhere, slides are rendered from template looks and use no AI images.

## 1. Plan

**From a saved idea?** Pass its `idea_id` (from `list_social_ideas`): the idea's title, angle and evidence become the brief unless you pass one, and the idea becomes used.

**Check what already exists.** `list_creatives` with a small `limit` shows recent carousels and posts, and how many creatives are left (`search` finds words in titles, `offset` pages back). If one on the same topic already exists, offer to fix or reuse it first: edits don't use the allowance, a new creative does.

**Ground it in an article when you can.** If the topic matches an existing article (`search`, or `list_articles` with a small `limit`), pass its `article_id`. The slides then follow the article's research. Writegarden never invents facts that are not in the brief or the article, so a vague brief gives a thin carousel.

**Write a brief** that gives the topic, the angle, the audience and the call to action. For example: "For owners deciding whether to hire a rental management company: the criteria to check before signing, as a quick checklist. End by inviting them to see how the company helps."

**Photos** (`photos`):
- **Expecting photos?** Look at `list_creative_photos` first. Each photo has a description, tags, `usable` and a 1-10 quality score.
- **`"auto"`** lets Writegarden pick. Use it only when relevant, usable photos exist.
- **A list of ids** gives you control over which photos are used.
- **`"none"`** makes slides without photos (text-only, or drawn without a subject where Higgsfield draws). This is the right choice when the workspace has no fitting photos.
- **Where Higgsfield draws,** the photos are its subjects: it keeps the real place, product or people.
- **Check the photos are really the brand's.** A screenshot of another website, another brand's products, a watermarked stock image, or recognisable people the user may not have consent for: point it out instead of using it.

**Style** (`style`), from the list the tool offers:
- **Show the looks first.** `list_creative_styles` returns each style with a sample cover drawn once from the workspace's own brand (attached as images, with links valid for an hour). Show them and let the user pick; if your client can't display the attached images, give the links. Missing samples start there on a connection allowed to make changes and take a minute or two; they don't use the workspace's allowance.
- **Higgsfield:** `ai:your-brand` (the default) follows the workspace's brand, logo and learned Instagram style. The named looks are `ai:minimal`, `ai:bold`, `ai:editorial`, `ai:collage`, `ai:visual-explainer`, `ai:brand-scene` and `ai:your-style` (this one needs the workspace's Instagram designs).
- **Templates:** omitted gives the workspace's default look. `instagram` uses the designs learned from its Instagram, `brand` the website brand only, `preset:<id>` one of minimal, bold, editorial, warm, midnight or pastel, and `surprise` a different preset each time.

**Slides:** leave `slides` as `"auto"` unless the user asked for a number. Where Higgsfield draws, `"auto"` needs 10 AI images left (only the slides made are counted); with fewer left, propose a fixed number.

## 2. Confirm, then create

Tell the user what you are about to make: topic, number of slides if fixed, photos or none, style, and how many creatives are left this month (`list_creatives`). Where Higgsfield draws, also say that each slide uses one AI image of the monthly allowance, and that the user needs to have accepted the Studio terms once in Writegarden → Studio. Get their go-ahead. Then call `create_carousel` with an `idempotency_key`.

## 3. Wait

Call `get_creative` with `include_previews: false` about 30 seconds after creating, then about every 20 seconds, until the status is one of these:
- **`ready`:** done. Now call `get_creative` once with previews to look at the slides.
- **`needs_attention`:** a photo became unavailable. Swap it with `update_creative_slide` (another `photo_id`, or `layout: "text_only"`).
- **`failed`:** it doesn't count against the allowance. Read the error, then retry with a new `idempotency_key` if it makes sense.

While the status is `queued` or `planning`, the title is still the raw brief. The real title appears once it is planned.

## 4. Review the copy before showing it

Read every slide's headline and body (they are in the JSON) and look at the previews. Check:
- **Spelling and accents** in the workspace's language. A missing accent ("Gestao" instead of "Gestão") is a real defect.
- **Mixed language.** English jargon in a Portuguese carousel, such as "reporting", "pricing" or "housekeeping": fine if the audience uses it, otherwise translate it.
- **Facts that may be outdated or risky.** Legal and regulatory claims, institution names (for example, Portugal's SEF was abolished in 2023 and replaced by AIMA), prices, statistics, years. If a slide states something you can't support from the article, soften it or remove it.
- **The brand.** The business name, the call to action, and the website or button text on the last slide.
- **Readability.** Text that is too long for the slide, or repeated slides.
- **AI-drawn slides:** check the text in the image against the copy in the JSON. AI images can misspell words.

**Fix problems with `update_creative_slide`.** On template creatives it is free and re-renders only that slide in about 10 seconds. On an AI-drawn creative, each call draws the slide again and uses one AI image, so put all of a slide's fixes in one call and mention the cost.
- **Limits:** headline up to 120 characters, body 260, kicker 40, button text 40.
- **Designs:** they must come from the `designs` that `get_creative` lists for the slide's role.

**Fix the caption and hashtags with `update_creative_caption`.** It is free and redraws nothing: `caption` replaces the whole caption, `hashtags` the whole list (up to 30). When a slide fix changes something the caption repeats, fix the caption in the same go.

**Client approval and planning.** `share_creative_for_approval` returns a review link for the user to send to their client, who approves or asks for changes without an account; `get_creative` then shows `client_approval` and `client_note`. `plan_creative` records when it should go out (`planned_for`) and marks it posted once it has gone out. `list_creatives` shows both for every creative, so you can answer "what's planned this week" or "what is the client still looking at".

**Posting, where the server has it.** Posting is switched on per server, so check whether `post_creative` is in your tool list.
- **It is:** `list_social_accounts` lists the connected Instagram accounts and Facebook Pages, and `post_creative` posts a ready creative to them now or at `scheduled_for` (a 9:16 post goes out as a Story). It publishes to the user's real accounts: name the accounts and the time and get an explicit yes first. `get_creative` then shows each post's `status` and `link`; `cancel_creative_post` cancels one still waiting. If no account is connected, the user connects one in Writegarden → Settings → Integrations.
- **It isn't:** Writegarden doesn't post from this server. The user downloads the creative from Writegarden → Studio and posts it themselves; mark it posted with `plan_creative` once they have.

**Changing a creative later.** When the user asks for changes to something already made ("shorter slide 2", "another hashtag"), edit it with these two tools. Only a different design, format or number of slides needs a new creative.

## 5. Present

Give the user:
- the title, and one line per slide;
- the caption and hashtags;
- the `app_url`;
- what you fixed and anything they should change themselves.

The download links in `get_creative` expire after an hour; the `app_url` doesn't.

## Single posts

`create_social_post` follows the same flow, with one image. It picks the best-fitting photo unless you pass one. Where Higgsfield draws, a post is one AI image. A story is a post in the 9:16 format.
