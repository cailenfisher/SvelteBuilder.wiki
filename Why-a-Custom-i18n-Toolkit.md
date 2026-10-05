## Why a Custom i18n Toolkit?

<!-- Paste-ready for the GitHub wiki. HTML comments like this one do not render. Resolve or delete each TODO before publishing. -->

Most applications have two kinds of translatable text. **Interface copy** (navigation, buttons, error messages) ships with the code. **Entity copy** (product names, post titles, descriptions) lives in the database and changes without a deploy. The JavaScript ecosystem generally handles these with two unrelated toolchains.

SvelteBuilder handles both with one addressing scheme and one read API. The read side is published separately as **[[diglossia](https://github.com/cailenfisher/diglossia)](https://github.com/cailenfisher/diglossia)**. Everything else described here (schema, loading, caching, admin) belongs to the SvelteBuilder scaffold.

None of the underlying patterns are new. The contribution is narrower: putting both kinds of copy behind the same key, component, and editing surface, in a package a SvelteKit app can adopt without adopting a server framework or CMS.

### Prior art

**Message libraries.** [[Paraglide JS](https://inlang.com/m/gerre34r/library-inlang-paraglideJs)](https://inlang.com/m/gerre34r/library-inlang-paraglideJs) is the default choice for SvelteKit interface copy, and it is very good at it. It compiles messages into typed, tree-shakable functions. Its own FAQ describes its boundary: it works best when message keys are known at build time. For CMS or other runtime content, it suggests mapping content IDs to generated messages, or having the CMS return content that is already localized. It also notes that a runtime library may fit better when most translations are only known at runtime.

That is a scope decision, not a flaw. Paraglide can still handle static interface copy alongside SvelteBuilder if you prefer compile-time checking for those strings.

[[sveltekit-i18n](https://github.com/sveltekit-i18n/lib)](https://github.com/sveltekit-i18n/lib) is runtime, SSR-capable, and supports custom loaders, including loaders that fetch from a database. The loader is a way to fetch message dictionaries from somewhere other than files. It does not provide a content model for localized entity rows: no entity addressing, no schema, and no answer to where editors manage the content.

**Entity translation.** Storing translated copy in a separate table keyed to the owning row is a well-established pattern:
- **[[Mobility](https://github.com/shioyama/mobility)](https://github.com/shioyama/mobility)** (Rails) is the most mature general solution. It supports multiple storage backends, fallbacks, and a content locale that is independent of the interface locale.
- **[[Vendure](https://docs.vendure.io/)](https://docs.vendure.io)** uses a translations relation per entity, closely resembling SvelteBuilder's link tables.
- **[[Strapi](https://docs.strapi.io/)](https://docs.strapi.io)** offers per-field localization in its i18n plugin.

In each case the pattern lives inside a server framework or CMS and is separate from the interface-copy system.

**Convergent approaches.** [[@sylphx/rosetta](https://www.npmjs.com/package/@sylphx/rosetta)](https://www.npmjs.com/package/@sylphx/rosetta) comes from the other direction: it stores interface strings in the database, keyed by hash and machine-translated. It does not model entity content, but it is evidence that others are also moving translation storage out of JSON files.

### What this leaves teams doing

SvelteKit teams with substantial database-backed content often end up with one of two architectures:

1. **Two systems.** Paraglide for interface copy, plus a headless CMS or hand-built tables for content. This works, but developers use two APIs with different failure modes, and editors have to know which system owns which string.
2. **One runtime engine plus a hand-built content model.** sveltekit-i18n or a custom `load` pattern, with fallback logic, scope partitioning, SSR hydration, and component wrapping rebuilt per project.

Neither gives you one component that reads interface copy and entity copy the same way.

### What SvelteBuilder does

All translatable content is runtime, database-backed content, interface labels included.

- **One addressing scheme.** Every string is addressed by `slug`, an optional `scope` (the owning table or model), and an optional `entityId`:
  ```svelte
  <LocalText slug="nav.home" />
  <LocalText slug="title" scope="post" entityId={post.id} />
  ```
  Developers do not decide which system a string belongs to.
- **Copy is not a deploy.** Interface labels and entity copy live in the same tables (`local_text`, `local_text_link`). Domain tables carry no `name`, `title`, or `description` columns; copy links to rows by scope and entity ID.
- **One editing surface.** *Planned (Phase 2):* a single admin UI for all translatable content. <!-- TODO: update status when the admin UI ships. -->
- **SSR-first.** The active locale's dictionary is loaded server-side and embedded in the initial HTML, so first paint is translated. *Known issue:* a first-render hydration edge case is being tracked on the roadmap. <!-- TODO: remove once the sentinel issue is fixed. -->
- **Scoped payloads.** Routes declare the scopes they need; the global scope plus declared scopes are loaded, and entity copy can be merged in on navigation (`merge()` in diglossia). <!-- TODO: state which parts of edge caching and tag-based invalidation ship today versus design intent. -->
- **Standard formatting.** ICU MessageFormat, via `intl-messageformat`, handles plurals, select, and locale-aware numbers and dates. Translators using Lokalise, Phrase, Crowdin, or Transifex get syntax they already know. <!-- TODO: say whether formatting happens in diglossia or in the scaffold. -->
- **Replaceable data layer.** diglossia does no fetching; it resolves lookups from a payload it is given. The scaffold builds that payload from Supabase (SuperPrototype) or Drizzle (Native).

### Tradeoffs

These are deliberate, and some are open.

- **Performance.** Compile-time messages are faster than runtime lookups. This has not been benchmarked here. The bet is that, for authenticated, application-shaped workloads, the difference is small next to auth checks, data fetches, and application bundles. <!-- TODO: replace with numbers once measured. -->
- **Every label is a row.** Editors change copy without a deploy, but you lose file-based review of copy changes in git. Translation-management tools need an export/import path. <!-- TODO: note whether one exists or is planned. -->
- **No `name`/`title` columns.** Ad hoc SQL and reporting need a join to read human-readable values, and a row with no linked copy has no readable identity in the database. <!-- TODO: state the mitigation (views, required default-locale copy, a slug column, etc.). -->
- **One locale for interface and content.** Mobility deliberately lets these differ, for example an English interface showing French content. diglossia currently resolves against a single user locale plus a fallback. <!-- TODO: confirm, and say whether this is intended. -->
- **No compile-time key checking.** Paraglide catches a mistyped key at build time; runtime slugs do not. <!-- TODO: note any codegen or lint rule, or state it plainly as a gap. -->

### Why intl-messageformat rather than [i18next](https://www.i18next.com/)?

[i18next](https://www.i18next.com/) is the dominant framework-agnostic runtime i18n library and a reasonable foundation. We chose `intl-messageformat` for two reasons:

1. **Shape fit.** i18next is a framework. It wants to own the dictionary, loading, caching, detection, and namespacing, which works well for static JSON in a repo but fits poorly with database-backed, entity-scoped rows. `intl-messageformat` is a primitive: it takes a message and returns a formatted string. The layers above it are the point of this toolkit, so owning them directly is the right tradeoff.
2. **Extractability.** The read layer now ships on its own as diglossia. A single formatting primitive is a cleaner base for that than a full i18n framework that other projects would have to adopt alongside it.