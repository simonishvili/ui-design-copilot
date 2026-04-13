# UI Design Copilot — Claude Skill

A Claude skill that turns Claude into a structured UI design reviewer and implementation partner for developers. It audits code and screenshots across four design lenses, enforces WCAG 2.1 AA accessibility, and always returns actionable fixes with real code — not just advice.

## What it does

- Detects your tech stack (React/JSX, Tailwind, vanilla CSS, Vue, CSS-in-JS) and tailors all suggestions to it
- Audits UI across **Visual Hierarchy**, **Spacing & Layout**, **Typography**, and **Accessibility**
- Flags issues as `BLOCKING` / `MAJOR` / `MINOR` with a reason and a concrete fix for each
- Returns corrected code, not just a list of problems
- Acts as a WCAG 2.1 AA linter — covers contrast, touch targets, keyboard access, focus indicators, semantic HTML, ARIA patterns, and more

## File structure

```
ui-design-copilot/
├── SKILL.md                      # Main skill — workflow, audit lenses, output format
└── references/
    ├── tokens.md                 # Spacing scale, fluid type scale, color system, shadows, radii
    └── wcag-checklist.md         # Full WCAG 2.1 AA checklist with common failures + ARIA patterns
```

## Installation

### Claude.ai (Skills / Projects)
1. Download or clone this repo
2. Upload `SKILL.md` as a skill in your Claude Project, or paste its contents into the Project Instructions
3. Upload `references/tokens.md` and `references/wcag-checklist.md` as reference files in the same Project

### Claude Code / API
Add the skill path to your `.claude/skills` configuration or reference it directly in your system prompt.

## Usage examples

**Code review:**
> "Review this button component for accessibility and spacing issues"
> *(paste your HTML/CSS/JSX)*

**Screenshot audit:**
> "What's wrong with this UI?"
> *(attach screenshot)*

**Quick accessibility check:**
> "Is this form accessible?"
> *(paste form code)*

**Full audit:**
> "Do a full design audit of this card component"

## What's inside the reference files

### `references/tokens.md`
- 4px-base spacing scale with Tailwind equivalents
- **Type-First Architecture** — typeface selection guide (Inter, Geist, Degular for UI; Playfair Display, Fraunces for headings), fluid `clamp()` type scale, optical letter-spacing table
- Color system with 60–30–10 rule, WCAG contrast minimums, safe color pairs
- Shadow scale, border radius scale, touch target minimums

### `references/wcag-checklist.md`
- Every WCAG 2.1 AA criterion relevant to UI components
- Common failure patterns for each criterion
- Ready-to-use ARIA code snippets: modal dialog, form error, live regions, screen-reader-only utility class

## Severity levels

| Level | Meaning |
|---|---|
| `BLOCKING` | WCAG failure — prevents access for some users. Fix before shipping. |
| `MAJOR` | Significant usability problem. High priority. |
| `MINOR` | Polish, consistency, best practice. Fix when possible. |

## License

MIT — use freely, modify as needed, contributions welcome.
