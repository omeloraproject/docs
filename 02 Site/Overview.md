---
type: app-spec
status: active
product: Site
repository: /Users/kyraezikeuzor/Developer/omelora-v2
github: omeloraproject/site
url: https://omelora.org
last_audited: 2026-12-06
---

# Site (omelora.org)

Omelora's public website: the story, projects, teams, volunteer activities and campaigns. Visitors browse, donate, start teams and sign up for activities here. Signed-in volunteer work happens in [[03 Bridge/Overview|Bridge]].

## Stack

- Next.js 16 and React 19. This Next.js version has breaking changes from older releases; read `node_modules/next/dist/docs/` in the repo before writing code.
- Mostly plain CSS per page (`app/**/*.css`). The reset in `globals.css` wipes Tailwind spacing, so Tailwind is rarely used.
- Fonts load with `next/font` in `app/layout.tsx`: DM Sans (`--font-dm-sans`), Inter (`--font-inter`), Sora (`--font-sora`). Deacon and Athletics load from `globals.css`.
- Design tokens come from `@omelora/sunrise/sunrise.css`, imported in `app/layout.tsx`. See [[01 Sunrise/Design System|Design System]].
- Data comes from Airtable (`lib/*.ts`). See [[05 Shared Data/Airtable|Airtable]].
- Donations go through Givebutter (`lib/givebutter.ts`).

## Pages

| Route | Page | Note |
|---|---|---|
| `/` | Landing page | Sora for descriptions |
| `/about`, `/why-us`, `/team` | Text pages | Sora for body text |
| `/volunteer` | Our Programs | |
| `/activities`, `/activities/[slug]` | Activities board and detail | [[02 Site/Activities\|Activities]] |
| `/projects`, `/projects/[slug]`, `/projects/[slug]/checkout` | Projects list, detail, checkout | [[02 Site/Projects\|Projects]] |
| `/teams`, `/teams/[slug]`, `/teams/new` | Teams list, team page, start a team | [[02 Site/Teams\|Teams]] |
| `/holiday-service-challenge-2026` | Campaign page and club sign-up | [[02 Site/Holiday Service Challenge\|Holiday Service Challenge]] |
| `/donate` | Donate | |

## Font rule on this site

Follows the Sunrise rule: Sora for anything people read as sentences, DM Sans for anything they scan or click, Inter for small grey details. The landing page and text-only pages use Sora for body text. Boards (activities, projects) never use Sora. On detail pages only the description or story is Sora.

Sora is still turned on through `app/font-trial.css`, which sets `--font-text` to Sora site-wide and keeps headings in DM Sans. Pages moved onto Sunrise set their fonts with `--sr-font-*` directly.

## Sunrise migration status

| Area | On Sunrise tokens |
|---|---|
| Activities board and detail | Yes |
| Project detail | Fonts only (`--sr-font-*`); colors still local |
| Landing, text pages, projects list, teams, navbar, footer | Not yet |
