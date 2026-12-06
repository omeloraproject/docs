---
type: campaign
status: active
product: Site
repository: /Users/kyraezikeuzor/Developer/omelora-v2
url: https://omelora.org/holiday-service-challenge-2026
dates: 2026-11-15 to 2026-12-18
last_audited: 2026-12-06
---

# Holiday Service Challenge 2026

A campaign for school clubs to raise money for education projects in Nigeria and Uganda. Part of [[02 Site/Overview|the site]].

## Where things live

- Every figure on the page (dates, goal, amount raised, budget, project cards, meeting link) is in `lib/campaigns/holiday-service-challenge-2026.ts`. Edit that file to change them.
- Club sign-up: `POST /holiday-service-challenge-2026/register` with club name and leader email. It saves the club as a Team with "2026 Holiday Service Challenge" in its Campaigns field, links it to every campaign project, and emails the leader (`lib/campaigns/holiday-signup-email.ts`).
- The amount raised is updated by hand in the config file.

## Key facts

- Dates: November 15 to December 18, 2026. Offline money due December 18.
- Goal: $8,000.
- Budget: 50 refurbished laptops, Starlink installation and first year, Divine Wounds Christmas gifts and essentials, Al Musa Charity Foundation holiday support.
- Partner team: Columbia UNICEF. Its earlier $600 stays with that team and is not counted toward this campaign.

## Data

Teams (Campaigns field), Team Projects and Projects. See [[05 Shared Data/Airtable|Airtable]].
