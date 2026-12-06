---

## type: ui-language status: active applies_to: [bridge, activities] last_audited: 2026-10-12

# UI Principles and Patterns

## Product character

Omelora apps should feel **warm, capable, direct, and human**. The visual language pairs generous white space and rounded surfaces with practical, high-clarity workflows. Warmth comes from Sunrise color and imagery; trust comes from restrained hierarchy, clear status, and predictable actions.

## Core principles

1. **Put the next useful action in sight.** Every screen should make the user’s next step obvious without hiding context.
    
2. **Separate discovery from operations.** Activities is open, inviting, and browseable. Bridge is authenticated, task-oriented, and role-aware.
    
3. **Use one semantic vocabulary.** Primary means the main action, destructive means risk, muted means supporting information, and status colors retain the same meaning everywhere.
    
4. **Prefer calm density.** Use dividers and spacing before introducing more cards, colors, or shadows.
    
5. **Show progress and state.** Loading, empty, success, error, disabled, full, approved, and pending states must be explicit in text—not color alone.
    
6. **Design responsive behavior intentionally.** Desktop sidebars become mobile navigation; split layouts become a single reading order; primary actions remain reachable.
    
7. **Write like a helpful coordinator.** Use specific verbs, short labels, and plain-language recovery instructions.
    

## Visual grammar

- Page background is white unless a branded entry/marketing moment benefits from Sunrise gradient imagery.
    
- Descriptions and primary content use strong charcoal foreground. Reserve muted-foreground for dates, counts, and supporting metadata.
    
- Borders are the default separator. Shadows are for interactive/elevated surfaces, not every container.
    
- Form fields use 44 px; discovery search uses 48 px with soft gray fill and rounded ends. Keep focus neutral and visible.
    
- Default control radius is 8 px; cards use 12 px; identity/status chips may be pill-shaped.
    
- Base content rhythm follows the 4 px spacing grid, commonly 8/12/16/24/32 px.
    
- Lucide is the shared icon language. Icons reinforce labels; do not replace unfamiliar actions with icons alone.
    

## Type roles

|Role|Recommended treatment|
|---|---|
|Page title|30–36 px, bold, tight line height|
|Section title|18–20 px, bold or semibold|
|Card/item title|16–18 px, bold|
|Body|16 px, normal, comfortable line height|
|Supporting body|14 px, normal, muted-foreground|
|Label/button|14 px, medium or semibold|
|Metadata|12 px, normal or medium, muted-foreground|

Bridge already centralizes some roles in src/styles/typography.ts. These should become documented/shared roles once Activities adopts them.

## Reusable interaction patterns

### Primary action

One visually dominant action per local decision area. Use primary color, verb-first label, visible focus ring, disabled state only when the reason is obvious, and progress text/spinner for asynchronous actions.

### Secondary and tertiary actions

Use outline for a meaningful alternative and ghost/text for navigation or low-emphasis actions. Do not use a second filled brand color merely to avoid prioritizing.

### Cards and rows

Cards are for independently meaningful objects. Rows are preferred for dense lists and review queues. A whole card/row may be clickable only if nested controls do not conflict and keyboard focus remains clear.

### Forms

Labels remain visible; placeholders are examples, not labels. Error copy states what happened and how to fix it. Preserve user input through recoverable errors. For identity lookup/sign-up, show the matched person before confirmation.

### Status

Use text + badge/icon. Success: emerald/green. Warning or pending: amber. Error/rejected/destructive: red. Informational/completed: sky/blue. Neutral/default: muted.

### Empty, loading, and error states

- Loading: name the operation when it may take more than a moment.
    
- Empty: distinguish a healthy zero state from missing/failed data; offer a relevant action.
    
- Error: preserve context, explain recovery, and avoid raw service language.
    

## Accessibility baseline

- Full keyboard operation and visible focus.
    
- Text contrast targets WCAG AA.
    
- Color never carries meaning alone.
    
- Inputs have programmatic labels and errors.
    
- Touch targets should be at least 40×40 px, preferably 44×44 px on mobile.
    
- Motion is optional and respects reduced-motion preferences.
    
- Responsive reading order matches the task order.
    

## Content conventions

- Navigation uses nouns: Activities, Projects, Hours, Profile.
    
- Buttons use verbs: Sign up, Submit work, Request hours, Review application.
    
- Use sentence case.
    
- Use “you” for guidance and the exact object name for destructive/irreversible actions.
    
- Reserve “Omelora” for the organization and “Bridge” / “Activities” for products.

## Public UI reference update — 2026-10-13

The user's GoFundMe references and annotations govern the Activities overhaul. Use plain, regular-weight navigation links with no colored selected surface. Search is borderless soft gray with a simple dark icon. Keep descriptions charcoal and readable. Use photo-led project cards, minimal chrome, restrained actions, and no decorative eyebrow labels. Activity detail backgrounds are white; the warm gradient remains an optional brand asset elsewhere.
