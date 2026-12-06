---
type: decision-log
status: active
last_audited: 2026-10-15
---

# Decision Log

## 2026-12-06 — Sunrise 0.2.0 shared tokens and the font rule

- **Status:** accepted; on `main` in the sunrise and site repositories. 0.2.0 not yet published to npm.
- **Scope:** Sunrise, Site; Bridge and Forms to follow.
- **Decision:** Sunrise holds shared CSS tokens (`--sr-*`) generated from `src/tokens.ts`, matched to omelora.org's real colors. Fonts by role: Sora for anything read as sentences, DM Sans for anything scanned or clicked, Inter for small grey details. Boards never use Sora; detail pages use Sora only for the description or story. Fact tags use a grey outline.
- **Why:** The site mixed three fonts with no rule, and Sunrise only served Tailwind apps.
- **Consequences:** The site installs Sunrise from `vendor/omelora-sunrise-0.2.0.tgz` until it is published. Activities pages are fully on the tokens; project pages use the font tokens. Other site pages and Bridge move over later.

## 2026-12-06 — Docs organized by product

- **Status:** done.
- **Scope:** these docs.
- **Decision:** One folder per product (Site, Bridge, Forms), shared design notes in `01 Sunrise`, shared Airtable notes in `05 Shared Data`. The standalone Activities app's spec moved into the site's Activities note as history.
- **Why:** The docs only covered Bridge and the old Activities app; the site and the planned forms repository had no notes.

## 2026-10-15 — Activity batches replace Education Action project completion

- **Status:** accepted and implemented locally; live submission verification pending.
- **Scope:** Bridge.
- **Decision:** My Activities is the volunteer work hub. Letter writing uses typed letters at three per hour; other activities use proof pictures and their configured hours value. Each signup can have multiple reviewable batches. The completion form uses a narrow border-2 surface. Project navigation is retired without deleting historical records.
- **Why:** Kyra's October activity-only direction and form feedback.
- **Consequences:** Hours review remains the credit decision. Airtable gained one additive Activities.Completion Workflow field; existing evidence fields were verified. Newly director-created activities no longer create projects. Historical project routes and records require a separate retirement review before deletion.
- **Evidence:** Bridge `src/components/activity/ActivityBody.tsx`, `src/app/api/person-activities/[claimId]/complete/route.ts`, `src/app/activities/[slug]/page.tsx`, and `scripts/test-activity-completion.mjs`.

## 2026-10-13 — Adopt the restrained GoFundMe reference direction

- **Status:** accepted and implemented locally; visual verification pending.
- **Scope:** Activities and Sunrise; Bridge migration remains separate.
- **Decision:** Plain navigation without colored selection, soft-gray rounded search, charcoal descriptions, white detail pages, neutral labels/avatars, photo-led projects, single instructions sequence, and focused support panels.
- **Why:** Explicit user corrections and annotated PDF/screenshot references; favor simple foundations without extra UI dependencies.
- **Consequences:** Sunrise exports SearchInput and uses flat surfaces/neutral focus. Activities installs a local Sunrise tarball so clean installs retain the changes. Existing workflows remain; supply totals use actual records only. No registry publication or deployment.
- **Evidence:** Activities and Sunrise repositories; Activities Page.pdf, Projects Page.pdf, and user-supplied navbar/search/body-copy screenshots.
- **Validation:** Production build, TypeScript, ESLint, Sunrise build, and five claim tests passed. Browser preview blocked by approval-review usage limit; visual and live interaction checks pending.


Record durable visual, interaction, information-architecture, and ownership decisions here. Newest decisions go first.

## Template

### YYYY-MM-DD — Decision title

- **Status:** proposed | accepted | superseded | deprecated
- **Scope:** Sunrise | Bridge | Activities | all apps
- **Decision:** What is true going forward.
- **Why:** User/product rationale.
- **Consequences:** What changes, what stays local, and migration notes.
- **Evidence:** Repository paths, mockups, or linked notes.

## 2026-10-12 — Establish the Omelora Apps vault as the context hub

- **Status:** accepted
- **Scope:** all apps
- **Decision:** The Omelora App Obsidian vault is the canonical human-readable hub for product structure, design language, assets, and decisions. Repositories remain implementation truth; conflicts must be surfaced and reconciled.
- **Why:** Avoid re-explaining context across Codex sessions and prevent Bridge/Activities drift.
- **Consequences:** Significant UI work should begin from [[00 Home|00 Home]] and end with context updates when durable behavior changes.

## 2026-10-12 — Sunrise owns shared UI foundations

- **Status:** accepted
- **Scope:** all apps
- **Decision:** Cross-app tokens and stable primitives belong in @omelora/sunrise. App repositories own product workflows and navigation.
- **Why:** Both Bridge and Activities already consume Sunrise; central ownership reduces drift.
- **Consequences:** Repeated local controls should converge through Sunrise rather than be copied between apps.

## 2026-10-12 — Preserve different product jobs

- **Status:** accepted
- **Scope:** Bridge, Activities
- **Decision:** Activities remains the public discovery/sign-up surface; Bridge remains the authenticated operations workspace.
- **Why:** Their audiences, density, and task models differ even though they share a brand.
- **Consequences:** Share tokens, behavior, and recognizable identity without forcing identical navigation or screen density.

## 2026-10-12 — Bridge uses blue for primary actions

- **Status:** accepted as current implementation; brand review pending
- **Scope:** Bridge
- **Decision:** Bridge primary, ring, and key action states use #1AA1FF with hover #178FDB and soft #EEF8FF. Activities retains default Sunrise orange.
- **Why:** This is the current intentional Bridge override in tailwind.config.ts.
- **Consequences:** The difference must stay semantic and consistent. Confirm long-term brand rationale before expanding the override to future apps.

## Needs decision

- [ ] Are current Sunrise color hex values final brand values or still placeholders from Zite?
- [ ] Should Bridge blue remain product-specific or become a named product-theme layer in Sunrise?
- [ ] Should activity-bg.jpg become the canonical warm brand background, be regenerated from Sunrise tokens, or be retired?
- [ ] Where should canonical logo/illustration files live?
- [ ] How should director mobile navigation group its ten destinations?
- [ ] When should semantic typography roles move from Bridge into Sunrise?
