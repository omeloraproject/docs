---
type: data
status: active
applies_to: [site, bridge, forms]
last_audited: 2026-12-06
---

# Airtable

The site and Bridge both read and write Omelora's Airtable data. The forms repository will too. Use the table names below in every app's notes so they describe the same records the same way.

> [!note] One base
> The site and Bridge use the same Airtable base (each reads it from its `AIRTABLE_BASE_ID` environment variable). A change to a table or field affects both apps, and the forms repository should use this base too.

## Tables

| Table | What a record is | Site | Bridge |
|---|---|---|---|
| Activities | A volunteer activity people sign up for | Reads (`lib/activities.ts`, `lib/projects.ts`) | Uses (`src/lib/airtable/`) |
| Claims | One person's sign-up for an activity | Writes on sign-up (`app/api/activities/sign-up`) | Uses (`src/lib/airtable/`) |
| People | A volunteer or member | Reads, looks up by email | Uses (`src/lib/airtable/`) |
| Projects | A project at a learning center | Reads | Uses (`src/lib/airtable/`) |
| Partners | A learning center or partner organization | Reads (project location, landing page) | |
| Donations | A donation, often from Givebutter | Reads and writes (`lib/airtable.ts`) | |
| Teams | A school club or group | Reads and writes (team sign-up, Holiday challenge) | |
| Team Projects | A team's link to a project and what it raised | Reads and writes | |
| Hours | Volunteer hours submitted for review | | Uses (`src/lib/airtable/`) |
| Applications | Volunteer applications | | Uses (`src/lib/airtable/`) |

Blank cells mean that app's code doesn't name the table, not that it never should.

## Fields to know

- Claims `Status`: "Claimed" for an active sign-up.
- Teams `Campaigns`: campaign names a team is registered for, such as "2026 Holiday Service Challenge".
- Activities `Completion Workflow`: added for Bridge activity batches (see [[99 Decisions/Decision Log|Decision Log]], 2026-10-15).
- Donations: Linked Person, Value, Donation Date, Comment, Donor Name, Status, Source, Slug, Id.

## Rules

- Field names must match the live base exactly. Don't rename a field without updating every app that uses it.
- Record a new table or field here, and in the Decision Log when it changes how an app works.
