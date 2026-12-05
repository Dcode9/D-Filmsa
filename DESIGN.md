# Design System: D’Films

**Repository:** `Dcode9/D-Filmsa`
**Live URL:** `https://d-films.vercel.app`
**Ecosystem:** D’Verse Curated Film & Educational Screening Portal

## 1. Visual Theme & Atmosphere

D’Films is designed as a quiet, cinema-grade editorial screening room inspired by Criterion, MUBI, and A24 programme notes. The atmosphere prioritizes the moving image and written synopsis over interface chrome: warm projection-room charcoal grounds, archival parchment ink, hairline structural dividers, and a single burnished ochre accent reserved for primary actions and active screening states.

- **Density:** Editorial balanced (5/10). Generous negative space around frames, concise copy, and structured hairline lists rather than boxed cards.
- **Variance:** Asymmetric editorial (7/10). Split hero, weighted 7:5 featured screening showcase, and a structured curriculum index rather than uniform 3-card rows.
- **Motion:** Quiet and intentional (4/10). Hardware-accelerated `transform` and `opacity` transitions only, tactile press feedback (`scale(0.96)`), and full `prefers-reduced-motion` support.

## 2. Color Palette & Roles

All colors are defined in a three-layer `:root` token system (primitive -> semantic -> component) with zero raw color literals permitted outside `:root`. Neutrals are tinted subtly warm to avoid sterile flat grays and pure black/white extremes.

### Primitive & Semantic Surfaces
- **Screening Room Charcoal** (`#11100E`) — `--surface-canvas`: Primary page background. Replaces pure black (`#000000`).
- **Projection Panel** (`#181614`) — `--surface-elevated`: Theater stage wells, featured dossier background, and sticky masthead base.
- **Warm Slate Lift** (`#211E1B`) — `--surface-interactive`: Hover state for film list rows and secondary controls.
- **Pressed Charcoal** (`#2A2622`) — `--surface-active`: Active/pressed neutral control fill.
- **Hairline Stone** (`#36312B`) — `--border-subtle`: 1px structural dividers, section rules, and inactive tile borders.
- **Stronger Stone** (`#524A41`) — `--border-strong`: Focused or hovered hairline borders.

### Ink & Typography Roles
- **Archival Parchment** (`#F3EDE2`) — `--ink-primary`: Primary headings, film titles, and active controls (contrast > 15:1 on `#11100E`).
- **Warm Linen** (`#D5CCC0`) — `--ink-secondary`: Body copy, film synopses, and maker’s note (contrast > 11:1 on `#11100E`).
- **Muted Ash** (`#A3998C`) — `--ink-muted`: Secondary metadata, durations, breadcrumbs, and footer colophon (contrast > 6.2:1 on `#11100E`).
- **Disabled Stone** (`#6E665C`) — `--ink-disabled`: Unavailable curriculum tiles (paired with explicit `Coming soon` label and native `disabled` attribute).

### Single Brand Accent
- **Burnished Ochre** (`#C88A3B`) — `--accent-solid`: Single brand accent (saturation ~57%, well below 80%). Reserved for the primary CTA, active screening indicator, and `:focus-visible` ring (contrast 6.4:1 on `#11100E`).
- **Bright Ochre** (`#DDA052`) — `--accent-hover`: Hover fill for primary actions.
- **Deep Ochre Ink** (`#14110D`) — `--accent-ink`: High-contrast dark ink paired on ochre button fills (contrast > 6.1:1).
- **Ochre Wash** (`#231B12`) — `--accent-tint`: Subtle tinted surface for active Class 9 highlight without neon glow.

### Image Edge Treatment
- **Neutral Still Outline** (`rgba(255, 255, 255, 0.1)`) — `--media-outline`: 1px inset outline on video stills and theater frames so dark imagery never bleeds ambiguously into the charcoal ground.

## 3. Typography Rules

Two primary families plus one strictly scoped numeral/timecode monospace family:

- **Display & Editorial Headings:** `Instrument Serif` (loaded from Google Fonts, weight 400). Used for page titles, film screening titles, and large curriculum numerals. Set with tight display leading (`1.06` to `1.14`), subtle negative tracking (`-0.015em`), `text-wrap: balance`, and `overflow-wrap: break-word; min-width: 0`. Never mix one italic word inside a roman heading.
- **Interface & Body Copy:** `Plus Jakarta Sans` (weights 400, 500, 600). Used for synopses, navigation, buttons, and metadata labels. Body size floors at `1rem` (`16px`) with unitless leading `1.55` and `max-width: 65ch`. All labels, tags, and nav links stay in natural sentence case without uppercase tracking.
- **Timecodes & Durations Only:** `IBM Plex Mono` (weight 400). Used exclusively for video runtimes (`05:47`, `02:52`) with `font-variant-numeric: tabular-nums`. Never used as a decorative label font.
- **Banned Families:** `Inter`, `Roboto`, `Arial`, `Space Grotesk`, `Times New Roman`, `Georgia`.

## 4. Component Stylings

- **Buttons:** Minimum `44px` height for touch accessibility. Primary button uses solid Burnished Ochre fill (`#C88A3B`) with Deep Ochre Ink (`#14110D`), `6px` crisp radius, and zero outer glow. Secondary buttons use transparent fill with `1px` Hairline Stone border (`#36312B`). Every button implements hover (gated behind `@media (hover: hover)`), instant `:focus-visible` `2px` outline, `:active` tactile press (`transform: scale(0.96)`), and native `:disabled` styling.
- **Film Frames & Stills:** Clean 16:9 aspect-ratio frames with `4px` radius and 1px inset outline. Zero text captions overlaid on or apologizing beneath stills. Hover cue acts on the container border and play affordance without distorting the image.
- **Editorial Film Rows:** Separated by 1px hairline rules (`--border-subtle`) and vertical space rather than nested card boxes. Never a card inside a card.
- **Theater Player Stage:** Full-width 16:9 cinema container capped within the central grid, smooth opacity transition once the iframe loads, accessible keyboard navigation (`Escape` returns to programme), and a `role="status"` live region for link-sharing confirmation.
- **Curriculum Archive Tiles:** Compact editorial index grid for Classes 1 to 12. Active Class 9 uses Ochre Wash fill (`#231B12`) and crisp border; upcoming classes use native `disabled` buttons with reduced contrast, `cursor: not-allowed`, and explicit text status (`Coming soon`) rather than color alone or pulsing status dots.

## 5. Layout Principles

- **Container Cap:** Centered container capped at `1360px` (`--container-max`) with responsive gutters (`clamp(1rem, 4vw, 3rem)`). At `1920px`, outer gutters expand while content measure and column counts hold steady.
- **Overflow Safety:** `overflow-x: clip` on both `html` and `body` (never `overflow-x: hidden`, never `100vw`). Sticky masthead pairs with `scroll-padding-block-start: var(--nav-height)`.
- **Grid Discipline:** Image-bearing grid tracks always use `minmax(0, 1fr)`. Asymmetric ratios (`7fr 5fr` hero and featured screening split) collapse cleanly to a single column below `820px` and reflow down to `320px` with zero horizontal scroll.
- **Viewport Fit:** Hero headline, one-sentence lede, primary action, and featured screening frame all fit cleanly above the fold at `1280x800` and `1440x900`.

## 6. Motion & Interaction

- **Allowed Properties:** Explicit `transform`, `opacity`, `background-color`, `border-color`, `color` only. `transition: all` is strictly forbidden, as are animations on `width`, `height`, `top`, or `left`.
- **Timing & Easing:** Fast micro-states at `150ms ease-out`; view transitions at `260ms cubic-bezier(0.2, 0, 0, 1)`; instant `:focus-visible` ring (`0ms`).
- **Reduced Motion:** `@media (prefers-reduced-motion: reduce)` disables all keyframe animations and transform movement while preserving instant opacity and color state cues.
- **No-JS Resilience:** Static content remains visible by default without relying on JS to reveal hidden `opacity: 0` blocks.

## 7. Anti-Patterns (Banned)

- No pure black (`#000000`) or pure white (`#FFFFFF`) surfaces.
- No purple, indigo, or neon blue gradients, glows, or blurred aura orbs.
- No `Inter`, `Roboto`, or system-default display typography.
- No uppercase tracked small eyebrows, pill tags, or `LABEL // YEAR` headers.
- No middle-dot-joined meta strings (`A · B · C`), decorative pulsing status dots, or arrows glued to button text.
- No generic 3-equal-column card grids and no cards nested inside cards.
- No emoji icons anywhere (uniform 1.5px stroke inline SVGs with `aria-hidden="true"` only).
- No invented ratings, view counts, testimonials, or AI copy clichés (`empower`, `seamless`, `elevate`, `unleash`).
