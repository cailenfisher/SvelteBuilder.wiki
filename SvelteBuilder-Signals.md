Ongoing, DX and enterprise outcomes focused domain specific research on each key domain module. Pain points, happy points. Solve the problems people are actually having and go the extra mile, give them the experience they want. (this would probably be better if moved to to discussions).

# The Content Module: Why We Start With Newspapers

This page explains the reasoning behind `sveltebuilder-content` and the two supporting modules planned alongside it (`sveltebuilder-analytics`, and a deferred `sveltebuilder-advertising`). It records what the research showed, why a newspaper-first scope is the right first round, and how that scope maps onto SvelteBuilder's architectural invariants.

> [!NOTE]
> This is a rationale document, not an implementation spec. For schema, scopes, and component boundaries, see the module RFCs and ADRs. For the naming rules referenced throughout, see [Naming Conventions](Naming-Conventions).

---

## The thesis in one paragraph

Online newspapers are the single hardest test of a general publishing platform, and almost nobody currently serves them well. The two available options are WordPress (easy to start, but a sprawl of plugins that the newsroom experiences as a pile of disconnected third-party tools) and enterprise CMSes like Arc XP (powerful, but built around one newsroom's workflow and requiring a standing team of developers). SvelteBuilder's opening is the gap between those two: a coherent, convention-over-configuration newsroom platform where authoring, distribution, measurement, and — later — monetization sit on **one data model** instead of a plugin graph. If the ecosystem can replace the newspaper stack, the same primitives serve every lighter publishing case beneath it.

---

## Why newspapers, and why first

A newspaper exercises nearly every hard problem a content platform has to solve at once: multi-role editorial workflow, scheduling and embargoes, structured multi-format bodies, taxonomy and bylines, real-time reader analytics, machine-readable SEO output under unforgiving constraints, and ad operations. A blog exercises almost none of them. Building for the newspaper case forces the data model to be correct in ways a blog never would, and the correctness cascades downward — every simpler publisher is a subset.

This is the same principle that governs the rest of the ecosystem: **make the correct model cheaper than the naive one, and design the hard case first so the easy cases fall out for free.** We are retiring the existing `blog` module for exactly this reason. It modeled the easy case (a single copy blob per post) and would have had to be unwound to serve anything more demanding.

> [!IMPORTANT]
> The first round is **editorial-first**. It optimizes for the people who produce the paper — reporters, editors, desk staff — while keeping publishers/ops and readers firmly in view. Paywalls and subscriptions are **out of scope for round one**, but the data model must not preclude them.

---

## What the research showed

The research drew on newsroom UX studies, the Google News Initiative CMS directory, publisher-facing analytics and ad-ops literature, structured-data field guides, and first-hand accounts of teams migrating off WordPress. Five findings shaped the module design.

### 1. The CMS is experienced as "just a container"

The most consequential finding comes from the News Revenue Hub's newsroom UX study, which interviewed eight newsrooms and surveyed a larger set. Newsroom staff generally find WordPress easy for the narrow task of putting content online, but its ability to help them arrange content, distribute it, and evaluate performance is far weaker — and the business side, in particular, sees the platform as a mere container for a scattering of external tools rather than a system that addresses newsroom needs from within.

> [!NOTE]
> **Design consequence.** Coherence *is* the product. The reason to put analytics and newsletters on the content module's own data spine is precisely to stop the platform being "just a container." This is the whole argument for the module family.

- News Revenue Hub — *WordPress in the newsroom: workflows, pain points, successes, and opportunities*: https://fundjournalism.org/news/hub-report-wordpress-in-the-newsroom-workflows-pain-points-successes-and-opportunities/

### 2. Enterprise CMSes over-fit one newsroom's workflow

Arc XP — built by and for The Washington Post — is powerful but developer-intensive, and outside observers describe its architecture as arcane and inconsistently documented, with subscription and analytics modules that are broad but shallow. One ~200-person licensee keeps roughly ten Arc-trained developers on staff just to run it. That is not a platform a small or mid-sized paper can operate.

> [!NOTE]
> **Design consequence.** SvelteBuilder's edge is a **convention-over-configuration** newsroom model that a lean team can run without a standing platform-engineering group. The target sits deliberately between WordPress-sprawl and Arc-complexity.

- Google News Initiative — Arc XP CMS profile: https://newsinitiative.withgoogle.com/cms-providers/arc-xp/
- Reynolds Journalism Institute — *Top CMS solutions for newsrooms*: https://rjionline.org/news/top-cms-solutions-for-newsrooms/
- State of Digital Publishing — *Best CMS platforms for news sites*: https://www.stateofdigitalpublishing.com/digital-platform-tools/best-cms-platforms-for-news-sites/

### 3. Structured, component-based bodies are the modern standard

Every serious editorial tool has moved away from a single HTML blob toward structured, typed content — Arc's "power-ups," Eidosmedia's "Digital First Objects," Brightspot's typed content types. Structured bodies are what let a story be authored once and rendered to web, app, newsletter, and print without re-authoring. Open-source Superdesk makes the same promise: create a content item once, distribute it to multiple platforms. This directly informs the decision to replace the old blog module's single-blob body with a typed `article_block` model.

- Brightspot — Arc XP comparison (assignment desk, typed content, pre-publish checklist): https://www.brightspot.com/cms-resources/cms-selection-guide/arc-xp-cms-alternative
- Superdesk — open-source headless newsroom system: https://www.superdesk.org/
- WP Engine Newsroom — editorial workflow and publication checklist: https://wpengine.com/newsroom-platform/editorial-workflow-tools/

### 4. Newsrooms bolt on analytics — and then reconcile the tools

No newsroom relies on the CMS for analytics. They add Chartbeat for real-time editorial decisions, Parse.ly for historical and per-author trends, and Google Analytics underneath — then spend time reconciling why the numbers disagree. Critically, the metric that newsrooms *act* on is engagement (engaged time, scroll depth, recirculation), not raw pageviews. Chartbeat's real-time dashboard is used to reposition stories on the homepage live; Parse.ly's automated author/section/topic reports drive resource decisions (one paper grew a beat from 1.5 to 3 reporters on the strength of the data). These tools also lean privacy-forward relative to GA, which is both an editorial and a compliance signal.

> [!NOTE]
> **Design consequence.** A first-party engagement pipeline — measuring engaged time, scroll depth, and recirculation, privacy-forward by default — serves both real-time and historical needs from one source and removes the reconciliation tax. This is significant enough to warrant its **own module** (`sveltebuilder-analytics`) that depends on content but is not part of it.

- Media Copilot — *Chartbeat vs. Parse.ly: two approaches to the same newsroom problem*: https://mediacopilot.ai/chartbeat-parsely-comparison/
- Media Copilot — *Why mid-sized newsrooms choose Chartbeat*: https://mediacopilot.ai/why-mid-sized-newsrooms-choose-chartbeat-for-real-time-analytics/
- Media Copilot — *Why small newsrooms choose Parse.ly*: https://mediacopilot.ai/why-small-newsrooms-choose-parsely-content-analytics/
- Chartbeat — real-time data for publishers: https://chartbeat.com/resources/product/why-real-time-data-is-essential-for-publishers/

### 5. Structured-data output fails silently, and getting it right is high-leverage

For a newspaper, machine-readable SEO is not a nice-to-have — it is the difference between appearing in Google News / Top Stories and being invisible. The constraints are unforgiving: five required `NewsArticle` fields, timezone-stamped dates, a news sitemap pruned to a 48-hour / 1,000-URL window, and clean crawlable markup. The failures are silent — a single malformed `datePublished` can quietly drop stories from the index with no error surfaced, a problem practitioners report tracing across hundreds of sites. Meanwhile, the strongest single reason publishers cite for moving *to* Ghost is that it handles SEO correctly and automatically (sitemaps, canonical tags, semantic markup) — "done for you, leaving you more time to write."

> [!IMPORTANT]
> **Design consequence.** Structured-data output is a **platform guarantee, generated and validated at publish time — never hand-authored per article.** Doing the thing WordPress makes you get wrong, by default and correctly, is a concrete and demonstrable differentiator.

- Google Search Central — Article / NewsArticle structured data: https://developers.google.com/search/docs/appearance/structured-data/article
- SEO for Google News (Barry Adams) — *Structured data for news publishers*: https://www.seoforgooglenews.com/p/structured-data-for-news-publishers
- *Schema.org NewsArticle: a complete implementation guide for Google News* (news sitemap 48h window, IndexNow, validation): https://dev.to/mahmut_gndzalp_c736ac4b/schemaorg-newsarticle-a-complete-implementation-guide-for-google-news-in-2026-5e7g
- Sitebulb — *Technical SEO considerations for news publishers*: https://sitebulb.com/resources/guides/ink-to-code-technical-seo-considerations-for-news-publishers/
- Ghost vs. WordPress (built-in SEO, newsletters, memberships): https://ghost.org/vs/substack/

---

## What newspapers love (worth emulating)

Beyond avoiding WordPress's failure modes, the research surfaced a consistent set of features that publishers actively praise and switch platforms to get.

- **A genuinely pleasant writing surface.** The most-cited reason for switching to Ghost is the editor itself. Editorial-first means the authoring component is the crown jewel, not an afterthought — which is why the structured block editor is planned as a reusable `coreui` primitive.
- **A real-time editorial dashboard.** Concurrents, what's trending now, scroll depth, and over/under-performing placements on one screen, updated continuously — the Chartbeat model that editors use to make live homepage decisions.
- **Historical author/section/topic reporting.** Automated periodic reports delivered to editors, per-author and per-topic — the Parse.ly model that turns analytics into resourcing decisions.
- **Headline and image A/B testing.** Chartbeat's standout feature for mid-sized newsrooms; test variants live and promote the winner without touching the CMS. Maps cleanly onto structured content plus a curation surface.
- **Manual homepage/section-front curation.** Editors need to hand-place stories, not rely on reverse-chronological order — one of the specific control gaps newsroom staff named.
- **Native newsletters and memberships on one model.** Even with paywalls deferred, the reason Ghost beats a WordPress-plus-plugins stack is that audience, subscribers, and content share one system. Round one models subscribers and newsletters natively so gating drops in later without re-architecture.
- **An editorial-to-revenue bridge.** An emerging frontier: matching ad inventory to high-performing content in real time. Chartbeat itself now markets this. It is a natural SvelteBuilder advantage precisely because analytics and content will share a model — and a reason the advertising module, though deferred, is kept in mind rather than ignored.

- Ghost vs. Substack vs. WordPress — why publishers leave WordPress (plugin sprawl, maintenance, SEO): https://ricmac.org/2025/08/21/ghost-substack-eleventy-wordpress/
- Ghost vs. WordPress publishing — editorial focus and built-in newsletters: https://themex.studio/guides/ghost-vs-wordpress-publishing-which-fits/
- Chartbeat — editorial insight to ad revenue: https://chartbeat.com/

---

## How this maps onto the module family

The research supports **three modules on a shared data spine**, not one monolith. Coherence comes from the shared model, not from cramming every concern into a single package.

| Module | Role | Status |
| --- | --- | --- |
| `sveltebuilder-content` | Editorial-first core: articles, structured blocks, workflow/desks, taxonomy, bylines, scheduling/embargo, media/DAM, curation fronts, live coverage, SEO/structured-data output, newsletter capture | **Round one** |
| `sveltebuilder-analytics` | First-party engagement pipeline (engaged time, scroll depth, recirculation), real-time dashboard, historical reporting. Depends on content; not part of it | **Planned next** |
| `sveltebuilder-advertising` | Direct-sold, house, and programmatic ad operations; inventory, placements, delivery rules. Depends on content; shares the analytics event pipeline | **Deferred — kept in mind** |

The dependency direction is deliberate: **advertising and analytics both depend on content; content depends on neither.** A publisher can scaffold content alone, then add analytics and/or advertising. Ad-ops entities (campaign, line item, creative, advertiser billing) have nothing to do with authoring and would bloat the content core; the high-volume, privacy-sensitive analytics event pipeline deserves isolation and is the most reusable-across-domains piece. This keeps the CLI `add <module>` story clean and avoids re-creating the exact plugin-sprawl that drives newsrooms off WordPress.

---

## How the newspaper scope respects the invariants

Nothing about the newspaper focus bends the ecosystem's architecture — it stress-tests it.

- **No copy columns on entities.** Every user-facing string — headline, dek, block prose, caption, alt text, author bio, section label — is `LocalTextLink`-wired copy keyed by scope + entity id, never a column. A multilingual newsroom is where this rule pays for itself most visibly. The single deliberate deviation is reader-submitted comment text, which is runtime user data rather than editorial copy and never enters the dictionary — documented at the entity, exactly as the old blog module did.
- **Scope is implied by convention.** The `article` model resolves under the `article` scope, `article_block` under `article_block`, and so on. Scope is never a schema field or a prop.
- **`bigint` primary keys ecosystem-wide.** Required by the polymorphic `local_text_link.entity_id` column; the content entities follow suit without exception.
- **Two camps of components.** Camp 1 UI primitives (the block editor, tables, status pills) live in `coreui`, take plain string props, and never import `svelte-hermes`. Camp 2 entity components (`ArticleCard`, `BylineList`) live in the content module and own localized-copy resolution. The block editor edits a value; the host component wires that value to `LocalTextLink`.
- **Reuse before rebuild.** Any UI primitive the content module needs is resolved against `coreui` first and `logistic` second (elevating genuinely cross-domain primitives up to `coreui`) before anything new is written — the same "if two modules need it, it belongs in coreui" rule the ecosystem already follows.

---

## Open questions and deferred work

> [!WARNING]
> These are known gaps, recorded here rather than papered over.

- **The `LocalText` admin UI remains the load-bearing gap.** Article, block, and byline copy is entered through the shared `LocalText` admin surface, which does not yet exist. The content module will be structurally complete but not fully *usable* by a newsroom until that admin is designed and built. This is the most important adjacent piece of work.
- **Migration path for existing blog content.** Retiring the `blog` module is clean at the package level, but any real post data in a consuming project needs its own posts-to-articles migration story. Open until the content module ships.
- **Analytics module scope.** The content module should be ready to emit content-view and engagement signals, but the pipeline itself is a separate module with its own RFC (high-volume, append-only, privacy-forward). The seams are noted where they occur.
- **Advertising, deferred but not forgotten.** No ad schema, components, or routes are built in round one, but no modeling choice should assume ads will never exist — the editorial-to-revenue bridge is a deliberate future advantage.

---

## Full source list

- News Revenue Hub — WordPress in the newsroom: https://fundjournalism.org/news/hub-report-wordpress-in-the-newsroom-workflows-pain-points-successes-and-opportunities/
- Google News Initiative — Arc XP profile: https://newsinitiative.withgoogle.com/cms-providers/arc-xp/
- Reynolds Journalism Institute — Top CMS solutions for newsrooms: https://rjionline.org/news/top-cms-solutions-for-newsrooms/
- State of Digital Publishing — Best CMS for news sites: https://www.stateofdigitalpublishing.com/digital-platform-tools/best-cms-platforms-for-news-sites/
- Brightspot — Arc XP comparison: https://www.brightspot.com/cms-resources/cms-selection-guide/arc-xp-cms-alternative
- Superdesk — headless newsroom system: https://www.superdesk.org/
- WP Engine Newsroom — editorial workflow tools: https://wpengine.com/newsroom-platform/editorial-workflow-tools/
- Media Copilot — Chartbeat vs. Parse.ly: https://mediacopilot.ai/chartbeat-parsely-comparison/
- Media Copilot — Why mid-sized newsrooms choose Chartbeat: https://mediacopilot.ai/why-mid-sized-newsrooms-choose-chartbeat-for-real-time-analytics/
- Media Copilot — Why small newsrooms choose Parse.ly: https://mediacopilot.ai/why-small-newsrooms-choose-parsely-content-analytics/
- Chartbeat — real-time data for publishers: https://chartbeat.com/resources/product/why-real-time-data-is-essential-for-publishers/
- Chartbeat — editorial insight to ad revenue: https://chartbeat.com/
- Google Search Central — NewsArticle structured data: https://developers.google.com/search/docs/appearance/structured-data/article
- SEO for Google News — Structured data for news publishers: https://www.seoforgooglenews.com/p/structured-data-for-news-publishers
- Schema.org NewsArticle implementation guide: https://dev.to/mahmut_gndzalp_c736ac4b/schemaorg-newsarticle-a-complete-implementation-guide-for-google-news-in-2026-5e7g
- Sitebulb — Technical SEO for news publishers: https://sitebulb.com/resources/guides/ink-to-code-technical-seo-considerations-for-news-publishers/
- Ghost — vs. Substack (built-in SEO, newsletters, memberships): https://ghost.org/vs/substack/
- Ghost vs. WordPress publishing: https://themex.studio/guides/ghost-vs-wordpress-publishing-which-fits/
- Ghost / Substack / Eleventy / WordPress migration account: https://ricmac.org/2025/08/21/ghost-substack-eleventy-wordpress/