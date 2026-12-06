---
type: app-spec
status: active
product: Site
area: projects
repository: /Users/kyraezikeuzor/Developer/omelora-v2
url: https://omelora.org/projects
last_audited: 2026-12-06
---

# Projects (site)

Projects are the things Omelora raises money and supplies for at a learning center. Part of [[02 Site/Overview|the site]].

## Routes

- `/projects`: list of projects. Styles in `app/projects/projects.css` and `projects-page.css`. Uses Inter for its text, not yet Sunrise.
- `/projects/[slug]`: one centered reading column. Title, location line, campaign link, photo gallery, story, Give items (item picker, progress, checkout, share), Teams, Volunteer.
- `/projects/[slug]/checkout` and `/projects/order`: item checkout.

## Design

Styles in `app/projects/[slug]/project-page.css`.

| Part | Font |
|---|---|
| Title, location line, section headings, buttons, item names, team and activity names | DM Sans (`--sr-font-ui`) |
| Story paragraphs | Sora (`--sr-font-text`) |
| Grey line under each item, team and activity row | Inter (`--sr-font-meta`) |

Colors on this page are still local hex values; moving them onto `--sr-*` tokens is open work.

## Data

Projects, Partners (the learning center), Donations, Activities and Team Projects. See [[05 Shared Data/Airtable|Airtable]].
