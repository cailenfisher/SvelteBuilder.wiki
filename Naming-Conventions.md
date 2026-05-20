# Naming Conventions

> **"There are only two hard things in Computer Science: cache invalidation and naming things."**
> — Phil Karlton

---

## Why Naming Matters: Holistic User Experience

Naming is not a cosmetic concern. It is the connective tissue between the database, the code, and the interface — and therefore between developer experience (DX) and user experience (UX).

The principle here is **holistic user experience**: the best UX starts with idiomatic consistency from the data up. When an entity is called the same thing in the table, the type, the component, the route, and the label the user reads, there is no translation tax. Nobody — not a developer six months from now, not the user reading a confirmation message — has to reconcile competing vocabularies. Clear, hyper-consistent language across every layer is what makes a product feel coherent rather than assembled.

So these conventions are not arbitrary style rules. They exist to keep one name for one concept, end to end.

Two themes run through everything below:

1. **Singular by default.** A name describes *one* of a thing. We use the singular form everywhere it is technically possible. The single deliberate exception is REST endpoint paths (see below).
2. **Spell it out.** Abbreviations cost more in ambiguity than they save in keystrokes. Autocomplete makes length cheap. Full words are the default; `ID` is the rare sanctioned exception.

---

## Quick Reference

| Layer | Thing | Convention | Example |
| --- | --- | --- | --- |
| SQL | Table | `singular`, `snake_case` | `user_account` |
| SQL | Column | `snake_case` | `email_address` |
| SQL | Primary key | `id` | `id` |
| SQL | Foreign key | `<singular_table>_id` | `user_account_id` |
| SQL | Timestamp | `_at` suffix | `created_at` |
| SQL | Index / constraint | prefixed, descriptive | `idx_user_account_email` |
| API | REST path | `plural`, `kebab-case` | `/user-accounts` |
| API | JSON key | `camelCase` | `emailAddress` |
| TS/JS | Variable / function | `camelCase` | `userAccount`, `loadUser` |
| TS/JS | Class | `PascalCase` | `EventScheduler` |
| TS/JS | Type / interface / enum | `PascalCase`, singular, no prefix | `UserAccount`, `Locale` |
| TS/JS | Enum value | `PascalCase` | `Status.Active` |
| TS/JS | Constant | `SCREAMING_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| Svelte | Component | `PascalCase.svelte` | `UserCard.svelte` |
| Svelte | Route folder | `kebab-case` | `user-account/` |
| Files | Non-component module | `kebab-case.ts` | `format-date.ts` |
| CSS | Class | `kebab-case` (BEM) | `card__title--active` |
| CSS | Custom property | `--kebab-case` | `--color-primary` |
| HTML | Attribute / `data-*` | `kebab-case` | `data-user-id` |

---

## SQL / Database

### Tables — singular

Tables are named in the **singular** with `snake_case`. A table describes a single entity; a row *is* one of that entity, and the name maps cleanly to its TypeScript type.

```sql
create table user_account (
  id            uuid primary key default gen_random_uuid(),
  email_address text not null,
  display_name  text not null,
  created_at    timestamptz not null default now()
);
```

> A table describes a single entity. A row *is* one of that entity, and the name maps cleanly to its TypeScript type (`user_account` → `UserAccount`). This is the foundation of consistency from the data up.

Avoid SQL reserved words as bare table names. Because `user` is reserved in PostgreSQL, prefer a qualified singular name like `user_account` rather than reaching for the plural `users` as a workaround.

### Columns

Columns are `snake_case` and singular unless the column genuinely holds a collection.

Per preference, **no `is_` / `has_` prefixes** on boolean columns. Name the state directly:

```sql
active        boolean not null default true   -- not is_active
email_verified boolean not null default false  -- not has_verified_email
```

The `_at` **suffix is retained** for timestamps, as it reads as a natural-language clause rather than a type prefix:

```sql
created_at    timestamptz not null default now()
updated_at    timestamptz
deleted_at    timestamptz
published_at  timestamptz
```

### Primary and foreign keys

The primary key is always `id`. A foreign key is the **singular** referenced table name plus `_id`:

```sql
create table event_session (
  id              uuid primary key default gen_random_uuid(),
  user_account_id uuid not null references user_account (id),
  title           text not null,
  starts_at       timestamptz not null
);
```

### Junction tables

A join table is named for both singular entities it links, joined with an underscore, in a stable alphabetical order:

```sql
create table event_session_attendee (
  event_session_id uuid not null references event_session (id),
  user_account_id  uuid not null references user_account (id),
  registered_at    timestamptz not null default now(),
  primary key (event_session_id, user_account_id)
);
```

### Indexes and constraints

Give indexes and constraints predictable, descriptive names so they are self-documenting in migration diffs:

```sql
idx_user_account_email_address   -- index
fk_event_session_user_account_id -- foreign key
uq_user_account_email_address    -- unique constraint
```

---

## API / REST

### Endpoint paths — the one plural exception

REST endpoint paths use **plural**, lowercase, `kebab-case` nouns. This is the single deliberate concession away from singular: a collection endpoint genuinely returns many resources, and `GET /user-accounts` is the near-universal idiom that consumers expect.

```
GET    /user-accounts
GET    /user-accounts/42
POST   /user-accounts
GET    /user-accounts/42/event-sessions
```

The HTTP method is the verb — do not put verbs in paths (`/get-user-accounts` is wrong).

### JSON payload keys — `camelCase`

JSON keys are `camelCase`. The payload drops directly into JavaScript/TypeScript, so matching the language's variable convention keeps consumer code clean. Keys are singular unless the value is a collection.

```json
{
  "id": "8f3a...",
  "emailAddress": "ada@example.com",
  "displayName": "Ada",
  "createdAt": "2026-05-20T12:00:00Z",
  "eventSessions": [
    { "id": "1c2d...", "title": "Keynote", "startsAt": "2026-06-01T09:00:00Z" }
  ]
}
```

Because the database uses `snake_case` and the wire uses `camelCase`, convert case at the serialization boundary — one consistent transformation, applied in one place.

### Query parameters

Query parameters are `camelCase`, matching the JSON body style: `?pageSize=20&sortBy=createdAt`.

---

## TypeScript & JavaScript

Follow the standard ECMAScript idiom, with the preferences below layered on top.

### Casing by kind

| Kind | Convention | Example |
| --- | --- | --- |
| Variable, function, method | `camelCase` | `userAccount`, `loadEventSession()` |
| Class | `PascalCase` | `EventScheduler` |
| Type, interface, enum | `PascalCase` | `UserAccount`, `Locale` |
| Enum member | `PascalCase` | `SessionStatus.Active` |
| True constant | `SCREAMING_SNAKE_CASE` | `MAX_UPLOAD_SIZE` |
| Generic type parameter | single capital, or `PascalCase` | `T`, or `Data` |

### Types — singular, meaningful, no prefix

Type and interface names are **singular** `PascalCase`. **No `I` prefix** on interfaces and **no `T` prefix** on type parameters or aliases. The name is just the meaningful concept:

```ts
// Good
type Locale = 'en' | 'fr' | 'de';
type LocalText = Record<Locale, string>;

interface UserAccount {
  id: string;
  emailAddress: string;
  displayName: string;
  createdAt: string;
}

// Avoid
interface IUserAccount { /* ... */ }   // no I prefix
type TLocale = 'en' | 'fr';            // no T prefix
type UserAccounts = UserAccount[];     // name the type singular; pluralize the variable
```

A variable holding many of a thing is pluralized at the *variable*, not the type: `const userAccounts: UserAccount[]`.

Generic parameters may stay as single capitals (`T`, `K`, `V`) for small generic utilities, or use a plain `PascalCase` word (`Data`, `Error`) when that aids readability — but never a `T`-prefixed hybrid like `TData`.

### Booleans — no `is` / `has` prefix

Consistent with the database, boolean variables and properties name the state directly rather than using an `is` / `has` / `should` prefix:

```ts
// Good
let active = true;
let emailVerified = false;
const menuOpen = false;

// Avoid
let isActive = true;
let hasVerifiedEmail = false;
```

For functions that *return* a boolean, prefer a name that reads as a predicate without a type-style prefix — e.g. `canEditSession(user)` or `sessionHasEnded(session)` — choosing wording that stays a clear yes/no question.

### No abbreviations

Spell words out. Autocomplete makes length free, and full words remove ambiguity.

```ts
// Good
const userConfiguration = loadUserConfiguration();
function calculateRegistrationTotal() { /* ... */ }

// Avoid
const usrCfg = loadUsrCfg();
function calcRegTot() { /* ... */ }
```

The sole sanctioned exception is **`ID`**, which is universally understood: `userId`, `sessionId`. Other genuinely universal tokens that are arguably not abbreviations at all (`url`, `http`, `api`) remain acceptable.

### Acronym casing

Treat an acronym as an ordinary word — capitalize only the first letter in the relevant casing scheme. This follows the Google JavaScript Style Guide.

```ts
// Good
function getHttpUrl() { /* ... */ }
const apiKey = '...';
class HtmlParser { /* ... */ }

// Avoid
function getHTTPURL() { /* ... */ }
class HTMLParser { /* ... */ }
```

### Constants

Reserve `SCREAMING_SNAKE_CASE` for genuine compile-time, never-changing constants. A value that merely happens not to be reassigned (`const user = ...`) stays `camelCase`.

```ts
const MAX_RETRY_COUNT = 3;
const DEFAULT_LOCALE: Locale = 'en';
```

---

## Svelte

### Components — `PascalCase`

Component files are `PascalCase.svelte`, and the filename matches the component:

```
UserCard.svelte
EventSessionList.svelte
LocaleSwitcher.svelte
```

Component names are singular unless the component is inherently about a collection (`EventSessionList` is a list, so the `List` noun carries the plurality — the entity part, `EventSession`, stays singular).

### Routes — `kebab-case`

SvelteKit route directories are `kebab-case`. Route segments that represent a resource take the singular form, consistent with the rest of the stack:

```
src/routes/
  user-account/
    [id]/
      +page.svelte
      +page.server.ts
  event-session/
    [id]/
      +page.svelte
```

The `+page`, `+layout`, `+server`, `+error` files and their `.server` / `.ts` variants are framework-mandated — the `+` prefix and these names are fixed by SvelteKit and are not a convention you choose.

### Props, state, and events

- Props and `$state` / `$derived` variables are `camelCase`, following the JS variable convention: `export let userAccount;` or `let { userAccount } = $props();`.
- Booleans among props follow the no-prefix rule: a prop is `open`, not `isOpen`.
- Custom event names dispatched from a component are `camelCase`: `dispatch('sessionSelect', ...)`.

### Non-component modules

Plain `.ts` / `.js` modules — utilities, stores, server logic — use `kebab-case` filenames:

```
format-date.ts
flatten-dictionary.ts
get-content-by-slug.ts
locale.ts
```

A module that exports a single dominant class or type may instead be named for it in `PascalCase` (`UserAccount.ts`), but the default for utility modules is `kebab-case`.

---

## HTML

### Attributes

HTML attributes are `kebab-case`, as required by the HTML specification — this includes `data-*` and `aria-*` attributes:

```html
<button data-session-id="42" aria-label="Register for session">
  Register
</button>
```

### `data-*` attributes and the DOM

A `data-*` attribute is written `kebab-case` in markup but read back as `camelCase` through the `dataset` API. The platform performs this conversion automatically:

```html
<article data-user-account-id="8f3a"></article>
```

```ts
element.dataset.userAccountId; // "8f3a"
```

### `id` and `name`

`id` and `name` attribute values use `kebab-case`. Keep them singular and descriptive: `id="event-session-form"`, `name="email-address"`.

### Test hooks

Use a dedicated `data-testid` attribute for test selectors, so test hooks stay visually distinct from styling and behavior hooks. The value is `kebab-case`: `data-testid="user-account-card"`.

---

## CSS

### Class names — `kebab-case` with BEM

Class names are `kebab-case`. For structured component styling, use **BEM** — Block, Element, Modifier:

```
block          .card
block__element .card__title
modifier       .card__title--highlighted
```

```css
.event-session-card { }
.event-session-card__title { }
.event-session-card__title--highlighted { }
.event-session-card--compact { }
```

The block name is singular and matches the concept it represents — ideally the same word as the component and the entity behind it. This is the holistic-consistency principle applied to CSS: `EventSessionCard.svelte` styles `.event-session-card`, which renders an `event_session`.

### Custom properties

CSS custom properties are `kebab-case` with the leading `--`, namespaced by category:

```css
:root {
  --color-primary: #2563eb;
  --color-surface: #ffffff;
  --space-small: 0.5rem;
  --space-medium: 1rem;
  --font-size-body: 1rem;
}
```

### Scoped styles in Svelte

Svelte scopes component styles automatically, which removes the need for BEM purely as a collision-avoidance tool. BEM remains useful within a component for expressing element and modifier *relationships* clearly — but for a small component, plain semantic `kebab-case` class names are sufficient. Reserve full BEM for components complex enough that the structure genuinely aids readability.

---

## The Cross-Cutting Rule

Casing is the easy part — a linter can enforce it. The hard part, and the reason naming is one of Karlton's two hard problems, is **semantics**: choosing one true name for each concept and using it unchanged from the column to the type to the component to the label the user reads.

Before introducing a new noun, check whether the concept already has a name elsewhere in the stack. One concept, one name, every layer. That is what holistic user experience means in practice — and it is the standard this document exists to protect.