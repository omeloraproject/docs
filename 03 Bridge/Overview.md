---

## type: app-spec status: active product: Bridge repository: /Users/kyraezikeuzor/Developer/bridge url: https://bridge.omelora.org last_audited: 2026-10-15

# Bridge

## Product role

Bridge is Omelora’s authenticated operations workspace. It serves approved volunteers doing and reporting work, plus directors reviewing applications, activities, contributions, and hours.

**Experience goal:** make complex volunteer operations feel legible and encouraging, with a clear next action and trustworthy status at every step.

## Shared foundation

- Next.js 14, React 18, Tailwind 3.
    
- Uses @omelora/sunrise broadly: Button, Card, Badge, Input, PageShell.
    
- Uses Lucide icons.
    
- Root body uses background, foreground, and antialiasing from the shared preset.
    

## Intentional product layer

Bridge overrides Sunrise’s default warm primary with an operational blue:

|Token|Value|
|---|--:|
|bridge-action / primary / ring|#1AA1FF|
|bridge-action-hover / sunrise-600|#178FDB|
|bridge-action-soft|#EEF8FF|

This blue is for interactive action and focus—not generic informational status. Shared neutral, success, warning, and destructive semantics remain unchanged.

## Shell and navigation

Desktop uses a sticky 260 px left sidebar. Mobile uses a fixed, horizontally scrollable bottom navigation with safe-area padding. The shell reserves bottom space on mobile so content is not obscured.

### Volunteer navigation

1. Home
    
2. Activities
    
3. Hours
    
4. My Profile
    

### Director navigation

1. Home
    
2. Review Applications
    
3. Review Hours
    
4. Review Activities
    
5. Create Activity
    
6. Impact & Members
    
7. Volunteer Roundup
    
8. My Profile
    

The sidebar header identifies Bridge and changes its subtitle between Volunteer Portal and Directors Portal. The footer shows signed-in identity and Sign out.

> [!note] Mobile navigation pressure Ten director destinations exceed an ideal bottom-nav count. The current scrollable implementation works, but future IA should group secondary director tools behind a More/Operations destination instead of treating every route as equal.

## Semantic typography currently implemented

- pageTitle: 30 px semibold → 36 px on small screens and above
    
- sectionTitle: 20 px semibold
    
- cardTitle/body: 16 px
    
- bodySmall/label/metadata/button: 14 px
    
- helper/status: 12 px
    
- body copy uses relaxed leading; labels/buttons use compact leading.
    
- Implementation: src/styles/typography.ts
    

This role-based vocabulary should be preferred over scattered one-off text utilities and is a candidate for promotion into Sunrise.

## Core page families

### Entry and identity

- Sign in
    
- No-profile recovery
    
- Profile view/edit
    

### Volunteer workspace

- Dashboard/home
    
- Activities and activity details
    
- Claim work
    
- Submit work/evidence
    
- Hours summary and certificate
    
- Request hours
    

### Director operations

- Review applications
    
- Review hours
    
- Review activities
    
- Review contributions
    
- Create activity
    
- Impact & Members insights
    
- Volunteer Roundup
    

## Reusable Bridge patterns

- Dashboard summary cards and current-work lists
    
- Dense review tables with toolbar, pager, status, and detail dialog
    
- Role-aware navigation
    
- Activity completion workspaces with typed letters, photo proof, and reviewed batches
    
- Status badges for pending/approved/rejected/in progress
    
- Cached-resource loading and manual refresh
    
- Toast/inline confirmation for mutations
    

## Primary implementation references

- Shell: src/components/AppShell.tsx
    
- Navigation: src/components/AppSidebar.tsx
    
- Type roles: src/styles/typography.ts
    
- Dashboard: src/components/dashboard and src/app/dashboard/page.tsx
    
- Reviews: src/components/reviews
    
- Activity work: src/components/activity
    
- Shared config override: tailwind.config.ts
    

## Product-specific rules

- Prefer work status and next action over promotional content.
    
- Director views may be denser than volunteer views but retain the same token and focus behavior.
    
- Review dialogs must keep the object identity, evidence, current status, and decision actions visible.
    
- Mobile bottom navigation must never cover content, feedback, or submit controls.
    
- Cross-link to Activities when users need public discovery; keep authenticated tracking in Bridge.

## Activity completion — October 15, 2026

- My Activities is the volunteer's signed-up work list. The Education Action project navigation is retired; historical project records/routes are preserved, not deleted.
- Letter-writing activities collect typed letters directly in Bridge. Each submitted batch is a multiple of three letters, with three letters requesting one hour. Volunteers may submit later batches under the same signup.
- Other activities collect proof pictures. The requested hours are a snapshot of the activity's configured Hours Value, not an amount typed by the volunteer.
- Every batch creates an independently reviewable Hours request. Approval, rejection, and awarded hours remain director decisions; only approved Hours count as credited volunteer hours.
- The activity detail is a standalone, 760 px maximum-width page with a border-2 outer surface and border-2 completion form. Cached signup details render immediately while history loads. Draft letter text is kept locally in the browser and recoverable submission errors preserve it.
- Implementation: `src/app/activities/[slug]/page.tsx`, `src/components/activity/ActivityBody.tsx`, `src/app/api/person-activities/[claimId]/complete/route.ts`, and `src/app/api/hours/review/route.ts`.
- The additive `Activities.Completion Workflow` field is available for explicit Letters/Photo proof configuration. Existing activities fall back to their letter category/name until configured. Live schema was verified; live volunteer submissions were intentionally not created during development.
- Director-created activities now set Completion Workflow explicitly and do not set Creates Project. Historical project records/routes are preserved for later retirement review.
- Hours.Status in the live Airtable base defaults new rows to Submitted and has no Draft choice. BridgeBatch rows are only reviewable after a Submitted Date and evidence snapshot exist; interrupted reservations are treated as drafts inside Bridge and hidden from the director review queue.
    

## Open design work

- Consolidate legacy AppNav and LeaderShell/LeaderSidebar with the main AppShell where behavior overlaps.
    
- Rationalize director mobile information architecture.
    
- Move semantic typography roles into Sunrise after validating them in Activities.
    
- Standardize tables, dialogs, upload, and async-state components.
    
- Replace remotely hosted logo dependencies with a governed brand asset.
