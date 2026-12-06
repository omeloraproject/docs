---
type: hub
status: active
owner: Omelora
last_audited: 2026-12-06
scope: [site, bridge, forms, sunrise]
---

# Omelora Docs

> The product, design and data context for Omelora's apps.

Read this before designing or building anything for the site, Bridge, Forms or a future Omelora app. It records the shared design system, each app's structure, the shared data, source assets and decisions, so context doesn't have to be rebuilt in every session.

## Start here

**Shared by every app**
- [[01 Sunrise/Design System|Design System]]: tokens, colors, the font rule
- [[01 Sunrise/UI Principles|UI Principles]]: interaction and visual rules
- [[01 Sunrise/App Structure|App Structure]]: shells, navigation, page anatomy
- [[01 Sunrise/Components|Components]]: shared vs app-owned UI
- [[01 Sunrise/Design QA Checklist|Design QA Checklist]]: what "done" means
- [[05 Shared Data/Airtable|Airtable]]: tables the apps share

**Products**
- [[02 Site/Overview|Site]]: omelora.org, with [[02 Site/Activities|Activities]], [[02 Site/Projects|Projects]], [[02 Site/Teams|Teams]] and the [[02 Site/Holiday Service Challenge|Holiday Service Challenge]]
- [[03 Bridge/Overview|Bridge]]: signed-in volunteer and director workspace
- [[04 Forms/Overview|Forms]]: planned forms repository

**Supporting**
- [[06 Assets/Asset Registry|Asset Registry]]: reference images, logos, sources
- [[07 AI Context/Working With AI|Working With AI]]: how to use these docs as build context
- [[99 Decisions/Decision Log|Decision Log]]: dated decisions and open questions

## Product family

| Product | Audience | Primary job | Repository |
|---|---|---|---|
| Site | Public visitors, donors, club leaders, volunteers | Tell the story; browse projects and activities; donate; start teams; sign up | `~/Developer/omelora-v2` (omelora.org) |
| Bridge | Approved volunteers and Omelora directors | Do, submit, review and track volunteer work | `~/Developer/bridge` (bridge.omelora.org) |
| Forms | To be decided | Omelora's forms | not created yet |
| Sunrise | Anyone building an Omelora app | Shared tokens, Tailwind preset and core components | `~/Developer/sunrise` (`@omelora/sunrise`) |

The standalone Activities app (`~/Developer/activities`, activities.omelora.org) has been replaced by the site's `/activities` pages. Its old spec is kept as history in [[02 Site/Activities|Activities]].

## Folder layout

| Folder | Holds |
|---|---|
| `01 Sunrise` | Everything shared across apps: design system, principles, components, structure, QA |
| `02 Site`, `03 Bridge`, `04 Forms` | One folder per product. Add a note per major area. |
| `05 Shared Data` | Data every app touches |
| `06 Assets` | Reference images and the registry |
| `07 AI Context` | How assistants should use these docs |
| `99 Decisions` | The dated decision log, each entry tagged with the products it affects |

## Source-of-truth policy

1. **Shared visual rules live here and in Sunrise.** Document the rule here; implement tokens and components in `@omelora/sunrise`.
2. **Product notes describe product-specific structure.** Apps may differ in navigation and action colors, but each difference is written down.
3. **The repositories are the implementation truth.** When code and these docs disagree, check the shipped UI, settle the decision, then update both.
4. **Assets need a source.** Every visual reference gets a path or URL, intended use and status.
5. **Decisions are dated.** Add lasting choices to the Decision Log instead of leaving them in a chat.

## Design-system status

Sunrise 0.2.0 adds shared CSS tokens (`--sr-*`) and the font rule. The site's Activities pages use them fully and its project pages use the font tokens. Bridge still uses the 0.1.0 Tailwind preset with its own blue action color. The priority is moving each app onto the shared tokens one area at a time, not a visual reset.
