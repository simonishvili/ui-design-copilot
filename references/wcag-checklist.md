# WCAG 2.1 AA Audit Checklist

Conformance target: **WCAG 2.1 Level AA**

Use this checklist during a full accessibility audit. Mark each criterion as:
- ✓ Pass
- ✗ Fail (BLOCKING — must fix before ship)
- ~ Partial (MAJOR — needs improvement)
- N/A (not applicable to this component)

---

## Perceivable

### 1.1 Text Alternatives
| Criterion | Check |
|---|---|
| **1.1.1 Non-text content (A)** | All `<img>` have `alt`. Decorative images: `alt=""` and optionally `role="presentation"`. Icons used as buttons have `aria-label` or `aria-labelledby`. |

**Common failures:**
- `<img src="logo.png">` missing alt
- `<button><svg>...</svg></button>` with no accessible label
- `<img alt="image">` — generic alt is a failure (describe the content)

---

### 1.3 Adaptable
| Criterion | Check |
|---|---|
| **1.3.1 Info and relationships (A)** | Structure communicated via semantic HTML, not just visual appearance. Headings use `h1`–`h6`. Lists use `ul`/`ol`/`dl`. Tables use `<th>` with `scope`. Forms use `<fieldset>`/`<legend>` for grouped inputs. |
| **1.3.2 Meaningful sequence (A)** | Reading/tab order in DOM matches visual order. |
| **1.3.3 Sensory characteristics (A)** | Instructions don't rely solely on shape, size, location ("click the button on the right"). |
| **1.3.4 Orientation (AA)** | Content not locked to portrait or landscape. |
| **1.3.5 Identify input purpose (AA)** | Inputs use `autocomplete` attribute where applicable (`name`, `email`, `tel`, `current-password`, etc.). |

**Common failures:**
- `<div class="heading">` instead of `<h2>`
- `<div onclick>` used as a button
- `<table>` used for layout (not data)
- Missing `<label>` — placeholder text alone is not a label

---

### 1.4 Distinguishable
| Criterion | Check |
|---|---|
| **1.4.1 Use of color (A)** | Color is never the only means of conveying information. Error states: use icon + text, not just red border. Links: underline or another non-color indicator. |
| **1.4.3 Contrast (minimum) (AA)** | Normal text ≥ 4.5:1. Large text (≥18pt or ≥14pt bold) ≥ 3:1. |
| **1.4.4 Resize text (AA)** | Text scales up to 200% without loss of content or functionality. No fixed-height containers clipping text. |
| **1.4.10 Reflow (AA)** | Content reflows at 320px viewport width without horizontal scrolling (except for content that requires 2D layout: maps, data tables). |
| **1.4.11 Non-text contrast (AA)** | UI components (input borders, checkbox borders, button outlines) and informational graphics ≥ 3:1 against adjacent background. |
| **1.4.12 Text spacing (AA)** | No loss of content/function when: line-height ≥ 1.5×font-size, paragraph spacing ≥ 2×font-size, letter-spacing ≥ 0.12×font-size, word-spacing ≥ 0.16×font-size. |
| **1.4.13 Content on hover/focus (AA)** | Hoverable/focusable content (tooltips, dropdowns): dismissable without moving pointer, hoverable (pointer can move over it), persistent until dismissed. |

**Common failures:**
- `#999` text on `#fff` background = 2.85:1 ❌
- Input with only a bottom border: `border-bottom: 1px solid #ccc` = fails 1.4.11 (1.6:1)
- `overflow: hidden` on a fixed-height container that clips enlarged text
- Tooltip disappears when pointer moves to it

---

## Operable

### 2.1 Keyboard Accessible
| Criterion | Check |
|---|---|
| **2.1.1 Keyboard (A)** | All functionality available via keyboard. No keyboard traps (except modal dialogs, which must have a close mechanism). |
| **2.1.2 No keyboard trap (A)** | User can navigate away from any component using keyboard alone. |
| **2.1.4 Character key shortcuts (A)** | Single-character keyboard shortcuts can be turned off, remapped, or are only active on focus. |

**Common failures:**
- `<div onclick>` not focusable, not in tab order
- Custom dropdown closes on blur before user can reach its options
- Modal opened but focus not moved into it; Escape key not handled

---

### 2.4 Navigable
| Criterion | Check |
|---|---|
| **2.4.1 Bypass blocks (A)** | Skip navigation link provided for repeated content (nav, header). |
| **2.4.2 Page titled (A)** | `<title>` describes page purpose. |
| **2.4.3 Focus order (A)** | Tab order is logical and matches visual reading order. |
| **2.4.4 Link purpose (A)** | Link text describes destination. Avoid "click here", "read more" without context. Use `aria-label` to augment if needed. |
| **2.4.7 Focus visible (AA)** | Keyboard focus indicator is visible. Never `outline: none` without a replacement. Replacement must meet 3:1 contrast. |

**Common failures:**
- `* { outline: none }` or `button:focus { outline: 0 }` with no replacement
- `tabindex="-1"` on focusable elements without a programmatic reason
- "Read more" links with no additional context

---

### 2.5 Input Modalities
| Criterion | Check |
|---|---|
| **2.5.3 Label in name (A)** | For components with visible text label, accessible name includes that text. `aria-label="Submit form"` on a button that says "Submit" is fine. `aria-label="Go"` on a button that says "Submit" is a failure. |
| **2.5.5 Target size (AA)** | Interactive targets ≥ 44×44px (or use `min-height`/`min-width`/`padding` to achieve it). |

---

## Understandable

### 3.1 Readable
| Criterion | Check |
|---|---|
| **3.1.1 Language of page (A)** | `<html lang="en">` (or correct language code) present. |
| **3.1.2 Language of parts (AA)** | Language changes within page marked with `lang` attribute on the element. |

---

### 3.2 Predictable
| Criterion | Check |
|---|---|
| **3.2.1 On focus (A)** | Focusing a component doesn't automatically trigger a context change (form submission, navigation). |
| **3.2.2 On input (A)** | Changing a form control value doesn't automatically submit or navigate without warning. |

---

### 3.3 Input Assistance
| Criterion | Check |
|---|---|
| **3.3.1 Error identification (A)** | Input errors identified in text and described to the user. Not just a red border. |
| **3.3.2 Labels or instructions (A)** | Labels or instructions provided for user input. Placeholder text is not a label. |
| **3.3.3 Error suggestion (AA)** | If an error is detected and suggestions are known, suggestion provided (unless it would compromise security). |
| **3.3.4 Error prevention for legal/financial/data (AA)** | Submissions are reversible, checkable, or confirmable. |

**Common failures:**
- `placeholder="Email address"` with no `<label>` — placeholder disappears on input, fails 3.3.2
- Error state only communicated via red color on input border, no text description
- `aria-required="true"` but no visual indicator that field is required

---

## Robust

### 4.1 Compatible
| Criterion | Check |
|---|---|
| **4.1.1 Parsing (A)** | No duplicate IDs. Elements properly nested. Opening/closing tags complete. |
| **4.1.2 Name, role, value (A)** | All UI components have an accessible name, role, and state. Custom components use ARIA roles correctly. |
| **4.1.3 Status messages (AA)** | Status messages (success alerts, loading states, errors) delivered to screen readers via `aria-live` or appropriate roles (`role="alert"`, `role="status"`). |

**Common failures:**
- `id="submit"` used on multiple elements
- `<div role="button">` missing `tabindex="0"` and keyboard event handlers
- Toast/snackbar appearing visually but not announced to screen readers
- Loading spinner with no `aria-live` region or `aria-label`

---

## Quick reference — ARIA patterns for common components

### Button (custom)
```html
<div role="button" tabindex="0" aria-pressed="false"
     onclick="toggle()" onkeydown="if(e.key==='Enter'||e.key===' ')toggle()">
  Label
</div>
```
Prefer native `<button>` — it handles all of the above for free.

### Modal dialog
```html
<div role="dialog" aria-modal="true" aria-labelledby="dialog-title">
  <h2 id="dialog-title">Dialog heading</h2>
  <!-- content -->
  <button onclick="close()">Close</button>
</div>
```
On open: move focus to first focusable element inside. Trap Tab within dialog. Escape closes. On close: return focus to trigger element.

### Form error
```html
<label for="email">Email <span aria-hidden="true">*</span>
  <span class="sr-only">(required)</span>
</label>
<input id="email" type="email" aria-describedby="email-error"
       aria-invalid="true" required>
<span id="email-error" role="alert">
  Enter a valid email address.
</span>
```

### Live region (toast/status)
```html
<!-- Polite: announced after current speech finishes -->
<div aria-live="polite" aria-atomic="true" class="sr-only" id="status"></div>

<!-- Assertive: interrupts current speech — use for errors only -->
<div aria-live="assertive" role="alert" class="sr-only" id="error-alert"></div>
```

### Screen-reader-only utility class
```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0,0,0,0);
  white-space: nowrap;
  border-width: 0;
}
```
