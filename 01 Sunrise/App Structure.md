---

## type: architecture status: active applies_to: [bridge, activities, future-apps] last_audited: 2026-10-12

# App Structure

## Family model

The product family shares brand, primitives, and behavior while preserving different jobs:

- **Activities** is the public front door for opportunity discovery and volunteer sign-up.
    
- **Bridge** is the signed-in workspace for participation, evidence, hours, projects, and director review.
    
- **Sunrise** is the shared implementation layer beneath both.
    

A user should recognize the same organization across products without mistaking one product’s workflow for another.

## Standard shell

Sunrise PageShell supplies:

1. optional desktop sidebar;
    
2. optional header/mobile-nav slot;
    
3. flexible main content;
    
4. constrained max-width or full-width content mode.
    

### Desktop

- Persistent left navigation for authenticated, multi-area apps such as Bridge.
    
- Top header for public or shallow-navigation apps such as Activities.
    
- Main content owns its page heading and task context.
    

### Mobile

- Sidebars collapse completely.
    
- Essential app navigation becomes a bottom bar or compact top navigation.
    
- Split panes stack in reading/task order.
    
- Avoid fixed elements that cover form feedback or final actions.
    

## Page anatomy

1. **App chrome** — product identity, primary destinations, account/session action.
    
2. **Page header** — title, concise context, optional primary action.
    
3. **Primary content** — the task, list, dashboard, detail, or form.
    
4. **Supporting content** — guidance, metadata, progress, secondary panels.
    
5. **Feedback layer** — loading, toast, inline validation, confirmation, and dialog.
    

## Navigation rules

- A destination appears once in the primary navigation.
    
- Public Activities navigation uses plain links and aria-current, without colored active fills. Authenticated app navigation retains its documented product treatment.
    
- Volunteer and director navigation may differ because responsibilities differ.
    
- Cross-product links clearly name the destination product.
    
- Preserve a reliable path back after entering detail or submission flows.
    

## Shared route concepts

|Concept|Activities|Bridge|
|---|---|---|
|Home|Public activities landing|Personalized dashboard/home|
|Activities|Browse available work|Browse/claim and track work|
|Projects|Public project groupings|Member projects and proposals|
|Work completion|Guidance/next steps|Submit evidence and request hours|
|Identity|Email lookup during sign-up|Authenticated profile/session|
|Review/admin|None in primary public app|Director review queues and insights|

## Responsive content templates

### Collection

Page header → filters/summary (if needed) → rows/cards → pagination/refresh → empty/error state.

### Detail + action

On desktop, primary detail at left and action/availability panel at right. On mobile, narrative and requirements come first, action follows at the earliest point that still provides informed consent.

### Dashboard

Greeting/context → summary cards → current work/projects → quick links. Personal actions first; organization-wide analytics belong to director surfaces.

### Review queue

Toolbar/search → table or compact rows → status → pager. Opening an item uses a dialog/detail surface with approve/reject or requested next actions.

## Data-state contract

Every data surface explicitly supports:

- initial loading;
    
- empty/healthy zero state;
    
- failed load with recovery;
    
- stale or refreshed state where relevant;
    
- mutation in progress;
    
- mutation success;
    
- mutation failure that preserves work.
    

## Future-app rule

A new Omelora app starts with Sunrise, this shell model, and the shared UI language. It earns deviations through a documented user/task need and a dated entry in [[99 Decisions/Decision Log|Decision Log]].
