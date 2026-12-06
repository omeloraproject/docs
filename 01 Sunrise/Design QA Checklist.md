---

## type: checklist status: active last_audited: 2026-10-12

# Design QA Checklist

Use this before calling an Omelora UI change complete.

## Context and ownership

- [ ] 
    
    Relevant app specification and Decision Log were read.
    
- [ ] 
    
    Existing repository implementation was inspected.
    
- [ ] 
    
    Shared behavior uses Sunrise or has a documented reason to stay local.
    
- [ ] 
    
    No new one-off hex, spacing, radius, shadow, or type choice duplicates an existing semantic token.
    

## Hierarchy and content

- [ ] 
    
    Page purpose and primary action are obvious.
    
- [ ] 
    
    Labels use nouns; actions use specific verbs.
    
- [ ] 
    
    Supporting text is concise and uses muted hierarchy.
    
- [ ] 
    
    Status is expressed in words, not color alone.
    
- [ ] 
    
    Cross-product links name the destination product.
    

## Interaction states

- [ ] 
    
    Default, hover, focus, active/selected, and disabled states are intentional.
    
- [ ] 
    
    Loading state names the operation when useful.
    
- [ ] 
    
    Empty state distinguishes healthy zero from failure and offers a relevant action.
    
- [ ] 
    
    Errors explain recovery and preserve input/context.
    
- [ ] 
    
    Success is visible and does not rely only on a disappearing toast.
    
- [ ] 
    
    Destructive actions are clearly distinguished and confirmed when appropriate.
    

## Accessibility

- [ ] 
    
    Keyboard order follows visual/task order.
    
- [ ] 
    
    Focus is visible with semantic ring tokens.
    
- [ ] 
    
    Inputs have labels; errors are associated with fields.
    
- [ ] 
    
    Icon-only actions have accessible names.
    
- [ ] 
    
    Text and essential UI meet WCAG AA contrast.
    
- [ ] 
    
    Touch targets are at least 40×40 px; 44×44 preferred on mobile.
    
- [ ] 
    
    Motion respects reduced-motion preferences.
    

## Responsive behavior

- [ ] 
    
    Verified at narrow mobile, wide mobile, tablet, and desktop widths.
    
- [ ] 
    
    Navigation transforms intentionally rather than merely shrinking.
    
- [ ] 
    
    Split layouts stack in correct reading order.
    
- [ ] 
    
    No horizontal overflow, clipped labels, or covered controls.
    
- [ ] 
    
    Fixed mobile navigation leaves safe content padding.
    
- [ ] 
    
    Long names, titles, email addresses, and status copy wrap/truncate intentionally.
    

## Visual consistency

- [ ] 
    
    Uses semantic type roles and shared font stack.
    
- [ ] 
    
    Spacing follows the Sunrise 4 px scale.
    
- [ ] 
    
    Controls use standard 40 px height unless there is a documented reason.
    
- [ ] 
    
    Card/control radii match the system.
    
- [ ] 
    
    Borders establish structure before extra shadows or colored surfaces.
    
- [ ] 
    
    Lucide icons use consistent size/stroke and reinforce text.
    
- [ ] 
    
    Imagery follows the Asset Registry and has suitable alt behavior.
    

## Product-specific

### Bridge

- [ ] 
    
    Volunteer/director role behavior is correct.
    
- [ ] 
    
    Review surfaces keep identity, evidence, status, and actions legible.
    
- [ ] 
    
    Bridge blue is used for action/focus, not as a generic status color.
    
- [ ] 
    
    Mobile bottom navigation does not obstruct content.
    

### Activities

- [ ] 
    
    Browsing remains public.
    
- [ ] 
    
    Apply, sign up, submit work, and request hours remain distinct.
    
- [ ] 
    
    Availability is visible before commitment.
    
- [ ] 
    
    Matched identity appears before sign-up confirmation.
    
- [ ] 
    
    Public UI stays lighter than Bridge operations UI.
    

## Verification evidence

- [ ] 
    
    Lint/typecheck/tests appropriate to the change pass.
    
- [ ] 
    
    Main path and at least one failure/empty path were exercised.
    
- [ ] 
    
    Changed screens were visually inspected.
    
- [ ] 
    
    Vault notes, asset registry, and decisions were updated when needed.