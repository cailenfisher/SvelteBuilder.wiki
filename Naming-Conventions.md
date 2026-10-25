# Naming Conventions

> **"There are only two hard things in Computer Science: cache invalidation and naming things."**
> — Phil Karlton

---

## The rule

**One concept, one name, every layer.** A concept has exactly one name, and it is used unchanged from the table to the type, the data module, the route, the component, the CSS class, the copy key, and the label the user reads. Only the letter case changes between layers, and each layer uses its platform's standard case.

This is about the people on both ends. A developer six months from now and a user reading a confirmation message should never have to reconcile two vocabularies for one thing. Clear, hyper-consistent language from the data up is what makes a product feel coherent rather than assembled.

Casing is the easy part, and a linter can check it. The hard part is semantics: choosing the one true name for each concept and refusing every shortcut away from it. Before introducing a new noun, check whether the concept already has a name somewhere in the stack.

Four habits follow from the rule:

1. **Singular, everywhere.** A name describes one of a thing: tables, types, routes, endpoint paths, folders, components, modules, copy keys. Only a variable or constant holding a collection is plural (`const inboundReceipts: InboundReceipt[]`).
2. **Spell it out.** No abbreviations. Autocomplete makes length cheap; ambiguity is expensive.
3. **Never drop the parent concept.** A child concept keeps its full name in every layer: `article_byline` is `ArticleBylineList`, never `BylineList`. A shorter everyday name is drift, not a nickname.
4. **Group by concept.** Every layer that has folders is organized by concept, not by file kind.

---

## One concept through every layer

`inbound_receipt` in the logistic module:

| Layer | Name |
| --- | --- |
| Table | `inbound_receipt` |
| Child table | `inbound_receipt_line` |
| Enum | `inbound_receipt_status`, values declared once in `INBOUND_RECEIPT_STATUSES` |
| Schema file | `schema/inbound-receipt.ts`, `schema/inbound-receipt-status.ts` |
| Type | `InboundReceipt`, `InboundReceiptLine`, `InboundReceiptStatus` |
| Composite type | `InboundReceiptWithCopy` |
| Data module | `inbound-receipt.ts`: `listInboundReceipt`, `getInboundReceipt` |
| Child data module | `inbound-receipt-line.ts`: `addInboundReceiptLine` |
| Route | `/admin/logistic/inbound-receipt`, `/admin/logistic/inbound-receipt/[id]` |
| View-model type | `InboundReceiptListView`, `InboundReceiptDetailView` |
| Component folder | `InboundReceipt/` |
| Component | `InboundReceipt/InboundReceiptCard.svelte` |
| Stylesheet | `InboundReceipt/inbound-receipt.css` |
| CSS class | `.inbound-receipt-card`, `.inbound-receipt-card__supplier` |
| Screen class | `.inbound-receipt-list-screen` |
| Copy key | `logistic.inbound_receipt.title`, `logistic.inbound_receipt.expected_at` |
| UI label | "Inbound receipts" |

Every new concept should fill this table the same way. If one row needs a different word, the concept's name is wrong, or the row is.

---

## Case by layer

| Layer | Case | Example |
| --- | --- | --- |
| SQL table, column, enum, enum value | `snake_case` | `inbound_receipt`, `expected_at`, `in_progress` |
| Route segment, REST path | `kebab-case` | `/inbound-receipt/42` |
| Type, component | `PascalCase` | `InboundReceipt`, `InboundReceiptCard` |
| Variable, function, prop, JSON key | `camelCase` | `inboundReceipt`, `listInboundReceipt()` |
| True constant | `SCREAMING_SNAKE_CASE` | `INBOUND_RECEIPT_STATUSES` |
| Component file | `PascalCase.svelte` | `InboundReceiptCard.svelte` |
| Any other file | `kebab-case` | `inbound-receipt.ts`, `inbound-receipt.css` |
| CSS class | `kebab-case`, BEM | `.inbound-receipt-card__supplier` |
| CSS custom property | `--kebab-case` | `--brand` |
| HTML attribute, `data-*` | `kebab-case` | `data-state` |
| Copy key | `snake_case` segments joined by `.` | `logistic.inbound_receipt.title` |

---

## Words

### No abbreviations

Spell every word out: `configuration`, not `config`; `navigation`, not `nav`; `image`, not `img`; `button`, not `btn`.

The sanctioned exceptions are tokens so universal that the short form *is* the word:

- `id`, `url`, `http`, `api`, `html`
- the size scale `xs`, `sm`, `md`, `lg`, `xl`
- a domain's own term, when the domain uses the short form (`sku`)

### Acronyms are words

Capitalize only the first letter, per the Google JavaScript Style Guide: `HtmlParser`, `getHttpUrl`, `userAccountId`. Never `HTMLParser`, `getHTTPURL` or `userAccountID`.

### Booleans name a state

No `is`, `has` or `should` prefix, in any layer: `active`, `email_verified`, `menuOpen`. A function that answers a yes/no question reads as one: `canEditArticle(article)`.

### One word per idea

Across every module, the same idea uses the same word:

| Idea | Word | Not |
| --- | --- | --- |
| A finished lifecycle state | `completed` | `complete`, `done` |
| A moment something happens | `<thing>_at` | `<thing>_date`, `<thing>_time` |
| A moment something stops applying | `<thing>_expires_at` | `<thing>_until` |
| Manual ordering of sibling rows | `position` | `ordinal`, `sort_order` |
| Severity of something gone wrong | `danger` | `error` |

Add to this table rather than introducing a second word.

### No generic names, code names or reused suffixes

- Domain code never uses `Item`, `Thing`, `Data`, `Info`, `Wrapper`, `Container`, `Manager`, `Helper` or `Stuff`. If a domain noun doesn't come to mind, the concept isn't understood yet.
- Comments, identifiers and docs use the real, current name of a thing, never an internal nickname or a former name.
- A suffix means one kind of thing. `View` is a view-model type, so no component is a `…View`.

### UI text

User-facing text is natural language, so it may be plural ("Inbound receipts"), but it uses the full concept name in headings, navigation and page titles. A short verb is fine on a button ("Receive"), because it names an action, not the concept.

---

## Database

### Tables and columns

Tables are singular `snake_case`. A row *is* one of the entity, and the name maps directly to its type (`inbound_receipt` → `InboundReceipt`). Avoid reserved words as bare names: `user_account`, not `user` or `users`.

```sql
create table inbound_receipt (
  id           integer generated always as identity primary key,
  supplier_id  integer references supplier (id),
  status       inbound_receipt_status not null default 'pending',
  expected_at  timestamptz,
  received_at  timestamptz,
  created_at   timestamptz not null default now()
);
```

- The primary key is always `id`.
- A foreign key is the referenced table's name plus `_id`: `supplier_id`, `user_account_id`.
- Timestamps end in `_at`.
- **No copy columns.** Domain tables never carry `name`, `title`, `label` or `description`. User-facing text lives in local text, keyed by the table name and row id.

### Enums

An enum is named `<table>_<column>` (`inbound_receipt_status`), and its values are `snake_case` (`in_progress`). The values are declared once, as a constant, and everything else derives from that declaration: the database enum, the TypeScript type, and any runtime list used for filters or validation.

```ts
export const INBOUND_RECEIPT_STATUSES = ['pending', 'partial', 'completed', 'cancelled'] as const;
export type InboundReceiptStatus = (typeof INBOUND_RECEIPT_STATUSES)[number];
```

### Join tables

A join table puts the owning concept first: `article_topic`, `article_section`. When the relationship is a concept in its own right, it takes that concept's name: a subscriber's link to a newsletter is a `newsletter_subscription`.

### Indexes and constraints

Prefix, table, then the full column names, `_id` included:

```sql
idx_inbound_receipt_supplier_id
idx_role_assignment_user_account_id
uq_live_coverage_article_id
```

---

## Server and API

### Data modules

Each table has one data module, named like its schema file (`inbound-receipt.ts`). A function lives in the module of the table its query starts from, and is named for a verb plus the full, singular concept name:

```ts
listInboundReceipt(supabase, filter)
getInboundReceipt(supabase, id)
addInboundReceiptLine(supabase, line)
```

The data module converts `snake_case` to `camelCase` once. Nothing downstream of it sees `snake_case`.

### REST paths

Singular `kebab-case` nouns. The HTTP method is the verb, so paths never contain one.

```
GET    /api/inbound-receipt
GET    /api/inbound-receipt/42
POST   /api/inbound-receipt
GET    /api/inbound-receipt/42/inbound-receipt-line
```

### Form fields

A form field's `name` is the column it writes: `name="supplier_id"`, `name="expected_at"`. The same word reaches the database unchanged.

---

## TypeScript

- **Types are singular and unprefixed:** `InboundReceipt`, never `IInboundReceipt`, `TInboundReceipt` or `InboundReceipts`.
- **Entity types derive from the schema** (`typeof inboundReceipt.$inferSelect`). They aren't written by hand.
- **Composite types** name the concept, then what's attached: `PickTaskWithLines`, `SupplierWithCopy`.
- **View-model types** name the concept, the screen and the `View` suffix: `InboundReceiptDetailView`.
- **Generic parameters** are a single capital (`T`) or a plain word (`Row`), never a hybrid like `TData`.
- **Single-letter names** are allowed only as one-line lambda parameters (`rows.map((r) => r.id)`).
- **Constants** in `SCREAMING_SNAKE_CASE` are reserved for true constants. A value that just isn't reassigned is `camelCase`.

---

## Components

### Extract on concept boundaries

If a block of markup or logic can be named with a single domain noun phrase, it becomes its own component, even if it will only ever have one consumer. A parent should read as a composition of intention-revealing names. Reuse is a bonus, not the reason to extract.

Don't extract on visual grounds alone. A styled wrapper with no concept behind it stays where it is.

### Names are hierarchical

A component's name is built the same way at every depth:

```
<ParentConcept><Qualifier?><Role>
```

The parent concept comes first, then any qualifier, then the role. Each level of nesting extends the name of the level above it:

```
InboundReceipt/                          a concept folder in the package
  InboundReceiptCard.svelte
  InboundReceiptList.svelte
  InboundReceiptSummary.svelte

inbound-receipt/[id]/                    the detail route
  +page.svelte
  InboundReceiptDetailHeader.svelte
  InboundReceiptLineTable.svelte
  InboundReceiptLineAddForm.svelte
  InboundReceiptLineReceiveForm.svelte
```

- **Every concept gets a folder**, named after it. No flat component directories. A component bound to one route (it posts to that page's actions or builds its links) sits beside that route instead, and the route directory is its folder.
- **A folder's primary component shares its name:** `Table/Table.svelte`, `Menu/Menu.svelte`.
- **Qualifiers go after the parent:** `ArticleAdminListView`, `RadioGroupItem`. Never `AdminArticleListView` or `RadioItem`.
- **The same rule applies at every depth.** There's no size below which it stops.

### Roles

The role is the last word of a component's name:

`Form`, `Field`, `Fieldset`, `List`, `Table`, `Row`, `Card`, `Detail`, `Summary`, `Header`, `Footer`, `Drawer`, `Modal`, `Search`, `Filter`, `Picker`, `Badge`, `Link`, `Queue`, `Board`, `Panel`, `Editor`, `Renderer`, `Figure`, `Bar`, `Path`, `Region`, `Matrix`, `Empty`, `Skeleton`

Some roles have a precise meaning:

- **`Form`** owns a `<form>` element, its action and its submit button. A component holding one input and its label is a **`Field`**. One grouping several inputs inside someone else's form is a **`Fieldset`**, and renders a real `<fieldset>`.
- **`View`** is never a component. It's the view-model type a loader returns. The component that shows one is a `…Detail`, `…List` or similar.
- **`Item`** is allowed only where the domain uses the word (`navigation_item`) and for primitives that are items of a parent (`MenuItem`, `AccordionItem`, `SelectItem`).

Add a role only when none of these fits.

### One concept, one component

Before creating a component, search for one that already represents the concept, by name and by behavior. Reuse or extend it rather than building a parallel version under another parent. When a second module needs a component, promote it to coreui. Two concepts never share a name: because `tag` is a concept, a link to a topic is a `TopicLink`, not a `TopicTag`.

### Props and callbacks

- Props are `camelCase`, and boolean props name a state (`open`, not `isOpen`).
- Callbacks are `on<Event>` (`onRemove`, `onDismiss`). Every bindable value has an `on<Value>Change` callback beside it (`onCheckedChange`, `onOpenChange`).
- Text that names something (a label, a title, an accessible name) is a `string` prop. Text that is content is a snippet. An overlay's opener is always a `trigger` snippet.

---

## CSS

### BEM, because there are no scoped styles

Components carry no `<style>` blocks and use no `:global`. Styles are plain stylesheets, so BEM is what keeps one component's rules off another's elements.

```css
.inbound-receipt-card { }
.inbound-receipt-card__supplier { }
.inbound-receipt-card--compact { }
.inbound-receipt-card__status--overdue { }
```

- **Block:** the component's name in kebab case. `InboundReceiptCard` is `.inbound-receipt-card`. The class, the component and the table share one name.
- **Element:** every styled element inside a component is `<block>__<part>`. Never a bare generic class such as `.icon`, `.body` or `.label`, which collides with other components and with application CSS.
- **Modifier:** a variant, size or class-expressed state is `<block>--<modifier>`, or `<block>__<part>--<modifier>` when it styles one part.
- **State from a library** (open, checked, highlighted) is a data attribute, never a class: `[data-state='open']`.

### Selectors

- Every selector names its own block, and every element it reaches has a class. `.article-card__dek p` would also hit every paragraph of a child component; give the element its own class instead.
- A rule reaches into a child component only through that child's public classes: `.article-card__media .media-asset-figure__image`.

### Stylesheets

- **One stylesheet per concept folder** in a package, named after the folder: `InboundReceipt/inbound-receipt.css`.
- **One stylesheet per block** beside a route, named after the block: `inbound-receipt-line-table.css`.
- **A screen's root class** is its view-model type with `View` replaced by `Screen`: `InboundReceiptListView` → `.inbound-receipt-list-screen`. This keeps it from colliding with the component the screen renders.
- **A layout's root class** is its route group: `.admin-layout`.

### Custom properties

Design tokens are named for the role they play: `--brand`, `--danger`, `--radius`, `--font-size-base`. An internal variable that isn't part of the theming surface starts with `--_` (`--_icon-rotate`), and application CSS never sets one.

---

## Copy keys

A module's copy key is the module, then the full singular concept, then the key:

```
logistic.inbound_receipt.title
logistic.inbound_receipt.empty
logistic.inbound_receipt.expected_at
```

- The concept segment is never shortened (`inbound_receipt`, not `receipt`).
- A key that labels a column uses the column's name (`expected_at`).
- Copy shared by every module has no module segment: `action.cancel`, `pagination.next`.
- Copy that belongs to a row (a supplier's name) is looked up by field, table and id: `localText('name', 'supplier', supplier.id)`.

Screens, components, manifests and seeds use the same full key.