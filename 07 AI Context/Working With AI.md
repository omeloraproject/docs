---

## type: ai-context status: active last_audited: 2026-12-06

# Working With AI

This vault is the persistent context layer for Omelora app work. It does not replace repository inspection; it tells an assistant (Claude, Codex or another) where to start, what is intentional, and which cross-app rules must stay aligned.

## Recommended opening prompt

> Use my Omelora docs vault (~/Developer/docs) as the product and design source of truth. Start with 00 Home, then read the relevant product folder (02 Site, 03 Bridge or 04 Forms), 01 Sunrise/Design System, 01 Sunrise/UI Principles, 05 Shared Data/Airtable if data is involved, and the Decision Log. Inspect the current repository before changing code. If implementation conflicts with the vault, surface the conflict and update the decision/context after we resolve it.

## Minimum context by task

|Task|Read first|
|---|---|
|Any site UI|00 Home → 02 Site/Overview → the area note (Activities, Projects, Teams, Holiday Service Challenge) → Design System|
|Any Bridge UI|00 Home → 03 Bridge/Overview → UI Principles → relevant Decision Log entries|
|Any form|00 Home → 04 Forms/Overview → 05 Shared Data/Airtable → Design System|
|Reading or writing Airtable data|05 Shared Data/Airtable → the product's overview|
|Shared component or token change|Design System → every product overview → App Structure|
|Navigation or page structure|App Structure → affected product note → Decision Log|
|Visual QA|Design QA Checklist → affected product note|
|New Omelora app|00 Home → Design System → UI Principles → App Structure → Airtable|

## Build workflow

1. **Retrieve context.** Read the relevant notes and current decisions.
    
2. **Inspect implementation.** Verify the current routes, components, tokens, package version, and responsive behavior.
    
3. **Name the scope.** Decide what belongs in Sunrise versus the app.
    
4. **Implement with semantics.** Reuse shared primitives and semantic tokens; avoid isolated hex values and copy-pasted controls.
    
5. **Verify states.** Cover responsive, keyboard, loading, empty, error, success, and disabled behavior.
    
6. **Update context.** Add durable decisions, new assets, route/IA changes, and shared component changes to the vault.
    

## Conflict protocol

When code, visual reference, and vault disagree:

1. identify the exact conflict;
    
2. distinguish current implementation from intended design;
    
3. do not silently normalize one into the other;
    
4. record the resolved choice with date, rationale, and affected products;
    
5. update both implementation and this vault when authorized.
    

## Documentation standard

- Use wiki links between related notes.
    
- Add frontmatter type, status, and last_audited.
    
- Include repository paths for implementation evidence.
    
- Mark uncertain items as proposed or needs-decision.
    
- Do not paste secrets, API keys, member data, or private submissions into design notes.
    
- Summarize system behavior; link to code instead of copying large code blocks.
    

## Definition of synced

A change is context-synced when:

- the shipped app reflects the approved decision;
    
- shared changes are implemented in Sunrise where appropriate;
    
- the affected app note is current;
    
- new or changed assets are registered;
    
- a durable decision is logged if the change alters shared language or architecture;
    
- last_audited is updated on materially reviewed notes.
    

## Handoff template

At the end of a substantial UI task, record:

- What changed
    
- Why it changed
    
- Shared vs app-specific ownership
    
- Routes/components affected
    
- New states or edge cases
    
- Assets added/changed
    
- Verification completed
    
- Follow-up work
    
- Decision Log link, if applicable