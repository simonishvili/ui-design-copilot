# Design Tokens Reference

Use these values when suggesting fixes. Always adapt to the user's stack (CSS variables, Tailwind classes, or raw values).

---

## Spacing scale (4px base unit)

| Token | Value | Use |
|---|---|---|
| `--space-1` | 4px | Icon padding, tight inline gaps |
| `--space-2` | 8px | Inner padding (compact components) |
| `--space-3` | 12px | Inner padding (default components) |
| `--space-4` | 16px | Inner padding (comfortable), section gaps |
| `--space-6` | 24px | Card padding, group spacing |
| `--space-8` | 32px | Section spacing (small) |
| `--space-12` | 48px | Section spacing (medium) |
| `--space-16` | 64px | Section spacing (large) |

**Tailwind equivalents:** `p-1` (4px), `p-2` (8px), `p-3` (12px), `p-4` (16px), `p-6` (24px), `p-8` (32px), `p-12` (48px), `p-16` (64px)

**Rule of thumb:** If two values are within 4px of each other in the UI, unify them to the nearest token. Arbitrary values like `padding: 13px` are a code smell.

---

## Typography — Type-First Architecture

### Typeface selection

| Role | Recommended fonts | Avoid |
|---|---|---|
| UI / body | Inter, Geist, Degular | Arial, Roboto, system-ui alone |
| Elegant headings | Playfair Display, Fraunces | Comic Sans, Papyrus |
| Monospace / code | JetBrains Mono, Geist Mono | Courier New |

**Selection rule:** Pick one UI font and one heading font maximum. Using both Inter (UI) and Playfair Display (headings) together is a strong, intentional pairing. Three or more typefaces almost always signals a lack of system.

---

### Type scale with fluid sizing

All sizes use `clamp()` for seamless mobile→desktop scaling — no awkward breakpoints.

| Token | Fluid value | Use |
|---|---|---|
| `--text-xs` | `clamp(11px, 1vw, 12px)` / lh 1.4 | Labels, captions, fine print |
| `--text-sm` | `clamp(13px, 1.2vw, 14px)` / lh 1.5 | Secondary body, helper text |
| `--text-base` | `clamp(15px, 1.5vw, 16px)` / lh 1.6 | Primary body copy |
| `--text-lg` | `clamp(18px, 2vw, 20px)` / lh 1.5 | Lead text, large labels |
| `--text-xl` | `clamp(20px, 2.5vw, 24px)` / lh 1.4 | H3 / card headings |
| `--text-2xl` | `clamp(26px, 3.5vw, 32px)` / lh 1.3 | H2 / section headings |
| `--text-3xl` | `clamp(32px, 5vw, 40px)` / lh 1.2 | H1 / hero headings |
| `--text-4xl` | `clamp(40px, 6vw, 56px)` / lh 1.1 | Display / marketing headings |

**Why `clamp()` over breakpoints:** A heading sized at `32px` on mobile and `56px` on desktop with only two breakpoints creates a visible jump. `clamp()` interpolates continuously across viewport widths, eliminating the snap.

**CSS variable setup:**
```css
:root {
  --text-xs:   clamp(0.69rem, 1vw, 0.75rem);
  --text-sm:   clamp(0.81rem, 1.2vw, 0.875rem);
  --text-base: clamp(0.94rem, 1.5vw, 1rem);
  --text-lg:   clamp(1.13rem, 2vw, 1.25rem);
  --text-xl:   clamp(1.25rem, 2.5vw, 1.5rem);
  --text-2xl:  clamp(1.63rem, 3.5vw, 2rem);
  --text-3xl:  clamp(2rem, 5vw, 2.5rem);
  --text-4xl:  clamp(2.5rem, 6vw, 3.5rem);
}
```

---

### Optical letter-spacing

Letter-spacing should counteract the natural tightening or loosening that happens at different sizes.

| Context | Value | Reason |
|---|---|---|
| Display headings (`--text-4xl`) | `letter-spacing: -0.02em` | Large type optically gaps — tighten to improve cohesion |
| H1 / Hero (`--text-3xl`) | `letter-spacing: -0.015em` | Same principle, slightly less aggressive |
| H2 / Section (`--text-2xl`) | `letter-spacing: -0.01em` | Subtle tightening |
| Body (`--text-base`) | `letter-spacing: 0` | Default tracking is correct at 16px |
| Small labels (`--text-xs`) | `letter-spacing: 0.01em` | Small type optically crowds — open slightly |
| ALL CAPS labels | `letter-spacing: 0.08em` | Uppercase needs significant tracking to read cleanly |

**Rule:** Never apply tight tracking (`-0.02em`) to body text or small sizes — it reduces legibility below 18px. Optical spacing is a display-size tool only.

**Full token example:**
```css
h1, .display {
  font-family: 'Playfair Display', serif;
  font-size: var(--text-4xl);
  line-height: 1.1;
  letter-spacing: -0.02em;
}

h2 {
  font-family: 'Playfair Display', serif;
  font-size: var(--text-2xl);
  line-height: 1.3;
  letter-spacing: -0.01em;
}

body, p {
  font-family: 'Inter', sans-serif;
  font-size: var(--text-base);
  line-height: 1.6;
  letter-spacing: 0;
}

.label, .caption {
  font-family: 'Inter', sans-serif;
  font-size: var(--text-xs);
  line-height: 1.4;
  letter-spacing: 0.01em;
}
```

---

### Additional typography rules

**Font weight:** 400 regular, 500 medium, 600 semibold, 700 bold. Avoid 300 (light) for body text — low contrast at small sizes.

**Line length:** Body copy constrained to `max-width: 65ch`. Lines shorter than 45ch or longer than 80ch hurt readability.

**Minimum body size:** Never use less than 16px (`--text-base`) for primary reading content. 14px is acceptable only for secondary/helper text.

---

## Color system (60–30–10 rule)

### Role definitions
| Role | % of UI | Purpose |
|---|---|---|
| Neutral / Background | 60% | Page background, surface, card backgrounds |
| Secondary | 30% | Borders, secondary text, inactive states |
| Accent / Brand | 10% | CTAs, links, highlights, focus states |

### Contrast minimums (WCAG 2.1 AA)
| Context | Minimum ratio |
|---|---|
| Normal text (< 18pt / < 14pt bold) | 4.5:1 |
| Large text (≥ 18pt or ≥ 14pt bold) | 3:1 |
| UI components (borders, icons, inputs) | 3:1 |
| Focus indicators | 3:1 against adjacent colors |

### Safe text-on-background pairs (approximate)
| Background | Safe text color | Ratio |
|---|---|---|
| `#ffffff` | `#595959` or darker | 7:1+ |
| `#f5f5f5` | `#595959` or darker | 6.6:1+ |
| `#1a1a1a` | `#e0e0e0` or lighter | 10:1+ |
| Primary blue `#0057B8` | `#ffffff` | 7.2:1 ✓ |
| Danger red `#D32F2F` | `#ffffff` | 4.6:1 ✓ |
| Warning yellow `#F9A825` | `#000000` | 7.1:1 ✓ |
| Success green `#2E7D32` | `#ffffff` | 4.5:1 ✓ |

**Tool to verify:** https://webaim.org/resources/contrastchecker/

### Common failures to flag
- Gray text on white: `#999999` on `#ffffff` = 2.85:1 ❌ (use `#767676` minimum = 4.54:1 ✓)
- Placeholder text: browser default `#757575` = 4.6:1 ✓ (acceptable but borderline)
- Disabled state: must still meet 3:1 for UI components if user needs to identify the element
- Color-only error states: red border alone is insufficient — add an icon or text label

---

## Elevation / Shadow scale

| Token | Value | Use |
|---|---|---|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.06)` | Subtle card lift |
| `--shadow-md` | `0 4px 8px rgba(0,0,0,0.10)` | Cards, dropdowns |
| `--shadow-lg` | `0 8px 24px rgba(0,0,0,0.12)` | Modals, popovers |
| `--shadow-xl` | `0 16px 48px rgba(0,0,0,0.14)` | Full-page overlays |

**Rule:** Only one shadow level per layer. Nesting a shadow-md inside a shadow-lg card creates visual noise. Flatten the inner component.

---

## Border radius scale

| Token | Value | Use |
|---|---|---|
| `--radius-sm` | 4px | Inputs, tags, small chips |
| `--radius-md` | 8px | Buttons, cards (default) |
| `--radius-lg` | 12px | Large cards, modals |
| `--radius-xl` | 16px | Panels, sheets |
| `--radius-full` | 9999px | Pills, badges, avatars |

**Rule:** Use one radius value per component family. Mixing 6px and 10px across similar components signals inconsistency.

---

## Touch target minimums

| Standard | Minimum size | Recommended |
|---|---|---|
| WCAG 2.1 AA (2.5.5) | 44×44px | 48×48px |
| WCAG 2.2 AA (2.5.8) | 24×24px with spacing | 44×44px |
| Apple HIG | 44×44pt | 48×48pt |
| Material Design | 48×48dp | 56×56dp |

To meet the target without changing visual size, add padding:
```css
/* Button that looks 32px tall but has a 44px tap area */
.btn {
  height: 32px;
  padding-block: 6px; /* visual */
  min-height: 44px;   /* tap area */
}
```
