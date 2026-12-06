---
type: design-system
status: active
package: "@omelora/sunrise"
version: 0.2.0
repository: /Users/kyraezikeuzor/Developer/sunrise
last_audited: 2026-12-06
---

# Sunrise Design System

Sunrise is Omelora's shared design system for the [[02 Site/Overview|site]], [[03 Bridge/Overview|Bridge]], [[04 Forms/Overview|Forms]] and future apps. It owns the shared visual decisions. Apps own their navigation, content, workflows and only the smallest documented overrides.

## Source

- Repository: `/Users/kyraezikeuzor/Developer/sunrise` (GitHub `kyraezikeuzor/sunrise`)
- Package: `@omelora/sunrise` on npm. 0.1.0 is published; 0.2.0 is on GitHub `main` but not yet published.
- The site installs 0.2.0 from `vendor/omelora-sunrise-0.2.0.tgz` until it is published. Bridge uses 0.1.0 from npm.

## Two layers

| Layer | File | Who uses it |
|---|---|---|
| Shared CSS tokens (`--sr-*`) | `src/tokens.ts` → `sunrise.css` | The site; any app, Tailwind or not |
| Tailwind preset and React components | `src/theme.ts`, `src/tailwind-preset.ts`, `src/components/` | Bridge, old Activities app (Tailwind 3) |

`src/tokens.ts` is the single source for the CSS tokens. Edit it, run `npm run build:css`, and commit both files. Apps import the CSS once at the root:

```ts
import "@omelora/sunrise/sunrise.css";
```

## Fonts by role

| Variable | Font | Use for |
|---|---|---|
| `--sr-font-ui` | DM Sans | headings, titles, buttons, inputs, labels, tags, small interface text |
| `--sr-font-text` | Sora | longer descriptions and paragraphs |
| `--sr-font-meta` | Inter | small grey detail lines and counts |
| `--sr-font-display` | Athletics | big display words |

**The rule:** Sora for anything people read as sentences, DM Sans for anything they scan or click, Inter for small grey details. Cards and lists on boards never use Sora. On detail pages only the description or story is Sora.

The font variables read the `next/font` variables first (`--font-dm-sans`, `--font-sora`, `--font-inter`), so load those fonts with `variable:` set to those names.

## Colors

| Token | Value | Use |
|---|---|---|
| `--sr-navy` | #10245a | selected pills, outline buttons, footer |
| `--sr-blue` | #0a6fd1 | links |
| `--sr-blue-dark` | #075aa8 | links on tinted backgrounds |
| `--sr-sun` | #ffc531 | main call-to-action button |
| `--sr-orange`, `--sr-red`, `--sr-pink`, `--sr-sky`, `--sr-cyan`, `--sr-lime`, `--sr-cream` | | brand accents from the site |
| `--sr-ink` | #111111 | headings and titles |
| `--sr-text` | #262626 | body text |
| `--sr-text-soft` | #333333 | long paragraphs |
| `--sr-muted` | #555555 | meta lines, counts, notes |
| `--sr-border` | #e5e5e3 | resting button, pill, tag and card borders |
| `--sr-border-strong` | #c4c8cf | input borders |
| `--sr-line` | #e4e7ec | dividers |
| `--sr-surface` | #f2f2f0 | quiet fills |
| `--sr-sky-tint`, `--sr-sky-edge` | #eef8fe, #a9d8f5 | callout banners |
| `--sr-danger` | #b42318 | errors |

## Sizes

- Text: `--sr-text-xs` .75rem, `sm` .88rem, `base` 1rem, `lg` 1.15rem, `xl` 1.5rem, `2xl` clamp(1.6rem, 2.6vw, 2.1rem)
- Spacing: `--sr-space-1` to `--sr-space-16`, in 4px steps
- Radii: `--sr-radius-sm` .5rem (tags), `md` .8rem, `lg` 1rem, `xl` 1.5rem, `full` 999px (buttons, pills)
- Buttons: heights 38 / 40 / 54px, 1.5px border, `--sr-btn-press-shadow` on the yellow call-to-action
- Layout: 1200px content width, 24px gutter (12px on phones)
- Focus: `--sr-focus`, 3px solid navy

## Tailwind preset (0.1.x scales)

These are the scales in `theme.ts` that the Tailwind preset and React components use. They predate the CSS tokens and don't match the site's colors yet; bringing them in line is open work.

### Color system

#### Brand ramps

|Token|Key values|Intended role|
|---|---|---|
|sunrise|50 #FFF9F2 · 500 #FF971E · 600 #D77D19 · 900 #793E0E|Default Omelora primary and warm brand actions|
|pink|50 #FDF2F8 · 500 #EC4899 · 600 #DB2777 · 900 #831843|Secondary emphasis|
|navy|50 #F8FAFC · 500 #64748B · 800 #1E293B · 900 #0F172A|Neutral depth and accent|

#### Semantic aliases

|Token|Value|Use|
|---|--:|---|
|background|#FFFFFF|Page and input background|
|foreground|#202124|Primary text|
|muted|#F7F7F5|Quiet surfaces and hover states|
|muted-foreground|#666A73|Secondary text|
|border|#E7E7E4|Dividers and control/card boundaries|
|ring|#525252|Neutral keyboard focus|
|destructive|#EF4444|Destructive/error action|
|card|#FFFFFF|Card surface|
|primary|sunrise-500|Default primary action|
|secondary|pink-500|Secondary colored action|
|accent|navy-800|Dark accent action|

#### Sunrise gradient

The shared background is a four-point warm mesh built from #FDB575, #FBE274, #FE9D7F, and #FF7B69. Tailwind name: bg-sunrise-gradient. The Activities reference image is a rasterized expression of this warm atmospheric direction; see [[06 Assets/Asset Registry|Asset Registry]].

### Scale

- Spacing: 0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64 px.
    
- Type sizes: 12, 14, 16, 18, 20, 24, 30, 36 px.
    
- Weights: 400, 500, 600, 700.
    
- Sans stack: Inter, Helvetica Neue, ui-sans-serif, system-ui, sans-serif.
    
- Mono stack: Fira Code, ui-monospace, SFMono-Regular, Menlo, monospace.
    
- Radii: 0, 4, 6, 8, 12, 16 px, and pill.
    
- Shadows: sm, default, md, lg. Use the lowest elevation that communicates hierarchy.
    

### Current primitives

|Primitive|Variants|Notes|
|---|---|---|
|Button|primary, secondary, outline, ghost, destructive; sm/md/lg/icon|2px focus ring + offset; disabled blocks pointer and lowers opacity|
|Card|default, elevated, outline, muted|rounded-xl; responsive 20–24 px padding|
|Badge|default, primary, secondary, success, warning, destructive, outline|pill shape; sm and md|
|Input|label, hint, error state|44 px height; 8 px radius; semantic border/ring|
|PageShell|sidebar slot, header slot, constrained/unconstrained main|Responsive layout skeleton; app nav stays app-specific|

### Ownership rule

Promote a UI rule into Sunrise when it:

- appears in two or more Omelora apps;
    
- has stable semantics across those apps;
    
- benefits from shared accessibility behavior; or
    
- is likely to drift if copied.
    

Keep it local when it is a product workflow, information architecture decision, data-specific presentation, or temporary experiment.

### Known gaps / next candidates

- Textarea and Select primitives aligned with Input
    
- Dialog / sheet and confirmation patterns
    
- Table, toolbar, pagination, and empty/loading/error states
    
- Header/navigation building blocks without hard-coding an app’s information architecture
    
- Unified typography roles beyond raw type sizes
    
- Asset package or stable hosted brand asset source
    
- Written contrast targets and dark-mode stance
    

### App overrides

Bridge intentionally overrides primary, ring, and sunrise-600 with its product action blue. See [[03 Bridge/Overview|Bridge]]. Activities currently uses the default orange primary. An override is acceptable only when recorded and used consistently; it must not silently redefine semantic status colors.

### 2026-10-13 implementation update

- SearchInput is exported from the package. It requires an aria-label and uses a 48 px soft-gray (#F5F5F5) rounded field with a dark icon and neutral focus. It adds no dependency.
- Button's filled variants no longer add shadows; Card's default is flat with a one-pixel border. Elevated remains an explicit option.
- Primary foreground is #202124 against the existing Sunrise orange for readable action text.
- Input height is 44 px. Focus token is neutral #525252; individual apps may retain documented overrides.
- Activities descriptions use foreground, not muted-foreground. Navigation styling stays app-owned.
- Canonical source and generated dist were rebuilt. Activities consumes a committed local package snapshot in vendor/ until a registry release is made. No package was published.
