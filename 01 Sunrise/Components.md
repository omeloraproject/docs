---
type: component-inventory
status: active
last_audited: 2026-10-12
---

# Component Inventory

This inventory separates shared primitives from product-specific composites and highlights convergence work.

## Sunrise primitives

| Component | Shared contract | Current use |
|---|---|---|
| Button | primary/secondary/outline/ghost/destructive; sm/md/lg/icon; focus and disabled behavior | Broad in Bridge; sign-up, contribution review, and refresh in Activities |
| Card + subcomponents | default/elevated/outline/muted; standard radius and padding | Broad in Bridge; Activities mostly uses local card markup |
| Badge | semantic status variants and two sizes | Bridge statuses; Activities uses local pills |
| Input | label, hint, error, disabled, focus | Bridge forms; Activities sign-up now uses shared Input |
| SearchInput | Required accessible name; soft-gray rounded search; neutral focus | Activities and Projects discovery |\n| PageShell | responsive sidebar/header/main slots; constrained or full-width | Both apps |

## Shared candidates

| Candidate | Evidence | Recommended ownership |
|---|---|---|
| Textarea / Select | Bridge forms and activity creation/review | Sunrise primitive |
| Dialog / confirmation | Bridge review dialogs and confirmations | Sunrise accessible primitive |
| EmptyState | Both apps render healthy-zero states | Sunrise pattern/component |
| AsyncState | Loading/error/retry repeated across data surfaces | Sunrise pattern; app copy stays local |
| Table + ReviewToolbar + Pager | Repeated across Bridge review queues | Start Bridge composite; promote stable parts later |
| AppHeader / product identity | Similar logo, product name, utility action across both apps | Sunrise building blocks; navigation stays local |
| Semantic typography roles | Implemented centrally in Bridge, recreated in Activities | Sunrise token/utility export |
| Avatar / identity summary | Bridge sidebar/profile and Activities matched-person flow | Shared primitive after behavior audit |
| Status mapping | Badge variants and Activities project statuses | Shared semantic helper + Badge |

## Bridge composites

- AppShell, AppSidebar, MobileNavigation
- DashboardView, SummaryCards, ActivityList, ProjectList, QuickLinks
- ReviewToolbar, ReviewPager, review tables, review dialogs, status wrappers
- ActivityBody and ActivityWorkspaces
- AttachmentFileUploader
- ProfileCard and ProfileForm
- RoundupPanels
- Hours certificate and summary table

These encode authenticated operations and may compose Sunrise primitives without becoming generic themselves.

## Activities composites

- ActivitiesHeader, ProjectsHeader, ActivityDetailHeader
- ActivitiesBoard and ActivityBoardRow
- ProjectCard and ProjectsCollection\n- ProjectDonationCart and ShareButton
- ActivityDetailClient
- SignUpPanel identity/sign-up state machine
- NextSteps and InstructionList
- CenterFlowerIcon

These encode public discovery and sign-up behavior. Their low-level surfaces should converge with Sunrise while their product composition remains local.

## Convergence order

1. Align semantic typography roles.
2. Replace local Activities control markup with current Sunrise Button/Input/Card/Badge where behavior matches.
3. Add missing form primitives and accessible Dialog to Sunrise.
4. Define shared empty/loading/error conventions.
5. Audit status semantics and remove local color mappings that conflict.
6. Extract header/identity building blocks only after both products' IA remains clear.
7. Version and document migrations before removing local implementations.

## Promotion checklist

Before moving a component into Sunrise:

- [ ] Used or clearly needed in at least two apps
- [ ] Same semantics in each app
- [ ] Keyboard, focus, disabled, and error behavior defined
- [ ] Responsive behavior defined
- [ ] Styling expressed with semantic tokens
- [ ] Escape hatch/className supported without weakening the contract
- [ ] Migration plan and examples documented
