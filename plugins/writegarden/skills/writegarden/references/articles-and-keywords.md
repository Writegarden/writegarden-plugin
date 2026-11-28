# Articles, keywords and clusters

## Contents

- Get oriented
- Read and edit an article
- Write a new article
- Keywords
- Topic clusters
- Autopublish
- Catalogue, Search Console and audits
- Live events

## Get oriented

- **Overview:** `get_workspace_summary` has the article counts by status, keyword counts, clusters, the latest AI visibility scan with its branded and non-branded mention rates, and the connected publishing destinations.
- **What's coming:** `get_content_calendar` with `days` shows what was published recently and what is scheduled.
- **Why the plan changed:** `get_strategy_news` lists each change with its cause and source, the topics waiting for an editor's OK, and the pages ranking #4 to #20 worth strengthening.
- **Articles:** `list_articles` takes `status` (planned, draft, review, approved, published, archived) and a small `limit`.
- **Search:** `search` looks through article titles and keywords in every workspace and doesn't say which workspace a result belongs to. Confirm with `fetch`, or with `get_article` and the `company_id`.
- **Automation:** `get_automation_settings` says whether Writegarden writes and publishes on a schedule, on which days and at what time (UTC).

## Read and edit an article

- **Read:** `get_article`. Use `max_chars` of 2000 to 4000 to skim, and the full length only when you will edit. The body can come back as HTML even though the field is called `body_markdown`; read it as the article's text.
- **Edit:** `update_article` changes the title, body, meta description, slug, or status (between `draft` and `review`).
  - **`expected_updated_at`** must be the `updated_at` that `get_article` gave you. If someone changed the article in between, you get `revision_conflict`: read it again and redo the edit on the new text.
  - **`body_markdown` replaces the whole body.** Send the complete text, never a fragment.
  - **What can be edited:** only Writegarden's own draft and in-review articles. Queued, published and imported articles are changed in the app.
  - **`status: "review"`** means "ready for a person to check".
- **Images:** `generate_article_image` draws one AI image for a draft or in-review article (ask first: it is paid). It returns the image's URL, the alt text and an `insert_html` tag. Put the tag where it belongs in the body with `update_article`.

## Write a new article (uses the plan, so ask first)

- **`generate_article`** writes an article for a `keyword_id`. Without one, it picks the workspace's best working keyword that hasn't been written about yet. It returns a `queue_id`.
- **`write_draft_with_ai`** turns a draft's notes into a full article for a keyword. Write the notes first with `update_article` (a title plus bullet points works well).
- **Waiting:** writing takes several minutes, and a workspace writes one article at a time. Poll `get_generation_status` with the `queue_id` every minute or two. When it has completed, it returns the draft's id and link.
- **When it fails:** `list_generations` shows the error. `retry_generation` starts it again and uses the plan like a new generation, so ask first. `cancel_generation` is free and deletes nothing already written.
- **Publishing:** the result is always a draft. Writegarden never publishes through these tools; the user publishes in the app.

## Keywords

Writegarden keeps two lists. **Working** keywords are the ones it writes articles for. **Suggested** keywords are kept as ideas.

- **List:** `list_keywords` takes `sort` (volume, difficulty, newest), `status` (`working` or `suggested` filters by list), `cluster_id` and `limit`. A null difficulty means Writegarden has none, not that the keyword is easy.
- **Add:** `add_keywords` adds up to 50 to the working list, optionally into a cluster. Keywords it already has are skipped and listed. New keywords have no search volume or difficulty yet.
- **Fill in the metrics:** `refresh_keyword_metrics` fetches them for working keywords. It is paid from the workspace's SEO research budget where research is switched on (see the `seo-research` skill: estimate with `dry_run: true`, then ask). Otherwise the user refreshes them in the app.
- **Change the list:** `set_keyword_status` moves keywords between `working` and `suggested`. Moving one to `suggested` cancels any article still waiting to be written for it, so say that before you do it.
- **Group them:** to cluster keywords, read `list_keywords`, propose the groups yourself, and create them once the user agrees.

## Topic clusters

- **List:** `list_clusters` shows each cluster's status, tier, pillar keyword and keyword count.
- **Create:** `create_cluster` takes a name and, optionally, keywords to move into it.
- **Update:** `update_cluster` renames a cluster, sets its status (pending, researching, done) or chooses its pillar keyword.
- **Move keywords:** `move_keywords_to_cluster` moves keywords in. Pass `cluster_id: null` to take them out of any cluster.

## Autopublish

`turn_off_autopublish` makes the articles Writegarden writes wait as drafts instead of being published. Confirm before using it. Turning autopublish back on is done only in the app, by a person.

## Catalogue, Search Console and audits (read-only, free)

- `list_products`: what the business sells (price, availability, category, rating, 60-day sales, product-page score); `kind: "services"` for services. Ground articles and posts in it instead of inventing offers.
- `get_catalog_map`: the categories, brands and collections the plan follows, with each category page's audit and the feeds' status.
- `get_search_performance`: Search Console clicks, impressions, CTR and position by query, page, date, country or device (editors only; about two days behind; up to two dimensions per call).
- `get_website_audit`: the latest website, store and E-E-A-T audits. Long lists are cut to their first items, with the total.

## Live events

A live event turns the user's own notes about something that happened (an event, a launch, a talk) into articles.

1. `create_live_event` with the notes, in the user's words. Ask first: it uses one of the month's live events.
2. `list_live_events` every minute or so. When the status is `awaiting_details`, answer its questions with `answer_live_event_question`, in the user's words: ask them, don't make the answers up.
3. When it is `topics_ready`, show the proposed topics. Approve them with `decide_live_event_topics` for one keyword (it must be in a cluster), optionally with an angle or edited topics. Ask first: approving queues an article on the plan. Or reject them with feedback, and Writegarden proposes again.
4. The article arrives as a draft, like any other.
