---
type: app-spec
status: active
product: Site
area: activities
repository: /Users/kyraezikeuzor/Developer/omelora-v2
url: https://omelora.org/activities
last_audited: 2026-12-06
---

# Activities (site)

Public board of volunteer activities on omelora.org, with a detail and sign-up page for each one. Part of [[02 Site/Overview|the site]].

## Routes

- `/activities`: "Volunteer Activities" board. Search, All / From home / In person filters, a count, then one row per activity: title, host and details line, "Supports" project links, sign-up avatars and count, View button. The whole row opens the activity. A banner below links to the [[02 Site/Holiday Service Challenge|Holiday Service Challenge]].
- `/activities/[slug]`: detail page. "← All activities" back link, title, host, grey-outline fact tags (From home, hours, due date), description, numbered Instructions, and a "Join this activity" box with spots filled, email sign-up and recent sign-ups.
- `/api/activities/lookup-person` and `/api/activities/sign-up`: email lookup and sign-up. Sign-ups are written to the Airtable Claims table; see [[05 Shared Data/Airtable|Airtable]].

## Design

Uses [[01 Sunrise/Design System|Sunrise]] tokens (`--sr-*`) in `app/activities/activities.css`.

| Part | Font |
|---|---|
| Board rows, titles, filters, search, buttons, tags, sign-up box | DM Sans (`--sr-font-ui`) |
| Grey details line and sign-up count on the board | Inter (`--sr-font-meta`) |
| Detail page description, instruction steps, sample box | Sora (`--sr-font-text`) |

Tags on the detail page use a grey outline (`--sr-border`), not a blue fill.

## History: standalone Activities app

Before the board moved onto omelora.org there was a separate Activities app (repository `/Users/kyraezikeuzor/Developer/activities`, activities.omelora.org). Its spec, last audited 2026-10-13, is kept below for reference. It is not the current design.

Public opportunity discovery, project exploration, and volunteer sign-up. Browsing is public; Bridge remains the authenticated work area.

### Design direction

Page spacing is centralized in globals.css: page-container provides a centered 1280 px maximum width and side padding of 24 px on mobile, 40 px from 640 px, and 64 px from 1024 px. Navigation, collections, details, loading states, and the mobile project action bar share it. Centered error states use the matching page-gutters rule.

Follow the user's annotated Activities Page / Projects Page PDFs and GoFundMe references. White backgrounds, strong charcoal descriptions, generous spacing, quiet dividers, and rounded photography. No decorative eyebrow labels or colored selected navigation. Newer user screenshots supersede older warm-gradient and colored-pill conventions.

- Header: One shared navbar across the homepage, collections, individual activities, and individual projects: Omelora symbol, plain Activities / Projects links, plain Sign in to Bridge link. Current destination uses aria-current without a colored background.
- Search: shared Sunrise SearchInput, 48 px tall, soft gray fill, rounded ends, dark search icon, neutral keyboard focus.
- Body: Geist in Activities; charcoal foreground for descriptions. Muted text is reserved for metadata.
- Activity taxonomy and partner labels are neutral. Status remains readable in words.

### Routes and structure

The landing heading is “Volunteer Activities.” Partner tags flow together with consistent gaps and wrap within a left-hand group; the dynamic partner count sits on the right at widths of 640 px and above, and below the tags on mobile.

- / and /activities: heading, description, non-linked semibold partner tags with Airtable Thumbnail images, search, Education / Fundraising / Programs columns. Tags include every partner with Active in its Status field, independent of projects or activity availability. Education uses the BookOpen icon. Mobile uses neutral category filter buttons.
- Activity entries: rounded thin-border cards with a plain, non-clickable title, availability/hours, short description, project preview, and View activity action. No category eyebrow above the title. Only View activity opens the activity; the whole project preview opens the project. The preview contains the project thumbnail and title, without repeating the partner name.
- /[slug]: white detail page; description and one continuously numbered Instructions sequence at left; availability, email lookup, explicit confirmation, and recent sign-ups at right. Neutral avatars. Continue in Bridge action; donation/supply activity types with a linked project point to that project's donations section.
- /projects: location filter and search above a three-column photo-led grid; two columns on tablet and one on mobile.
- /projects/[slug]: title above large project photo and description; desktop sticky support/share panel; partner tag; Donations supply selection and contribution review; How support works; available volunteer opportunities; Updates. Mobile has a bottom supplies/share action bar with content clearance.
- Loading and retry states are provided at the app level; existing project-detail states remain.

### Workflow and data

Existing Airtable fetching, routes, claim capacity rules, identity lookup, and sign-up confirmation are retained. No backend or data schema migration.

Project totals are computed from actual supply records. Pages no longer create sample school-supply estimates. Missing supplies show an honest empty state. Donor identities are not fabricated; no public donor feed is implemented because the current model does not provide it.

Supply selection is capped by remaining quantity. Contribution review hands off to an email to Omelora; it does not charge a payment or reserve supplies. Native sharing uses the browser share sheet with clipboard fallback.

### Shared implementation

Sunrise owns SearchInput, neutral focus, flat Button/Card surfaces, Input, and tokens. Activities owns navigation, collections, detail composition, and workflows.

Activities installs the updated Sunrise source from vendor/omelora-sunrise-0.1.0.tgz, recorded in package.json and package-lock.json. The canonical source is /Users/kyraezikeuzor/Developer/sunrise. This is a local packaged snapshot, not a published registry release; regenerate it after future Sunrise edits. Bridge was not migrated in this change.

### Verification

2026-10-13: production build (including TypeScript), ESLint, Sunrise build, and all five existing claim tests pass. Browser preview was blocked by an automatic approval-review usage-limit error; responsive visual inspection and live sign-up/donation interaction checks remain pending. No live sign-up or payment was submitted.
