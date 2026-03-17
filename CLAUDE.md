# Website Design Recreation — Project Guide

## Project Purpose
Recreate existing website designs with pixel-perfect fidelity using plain HTML and CSS.
No frameworks, no build tools, no dependencies unless explicitly required.

---

## Core Philosophy

- **Fidelity first.** Every spacing, color, font weight, and radius must match the reference design exactly. Never eyeball — use precise values.
- **Semantic over div-soup.** Use the right HTML element for the right job (`<nav>`, `<main>`, `<section>`, `<article>`, `<header>`, `<footer>`, `<button>`, etc.).
- **CSS custom properties everywhere.** Never hardcode a raw color, size, or spacing value outside of `:root`. Everything goes through tokens.
- **No unnecessary abstractions.** Three similar CSS rules are better than a premature utility class. Don't invent a system when a rule suffices.
- **Accessible by default.** Semantic HTML + proper ARIA only where native semantics fall short. WCAG 2.2 AA minimum.

---

## Design Token System

Define all tokens on `:root`. Use a 3-layer model:

```css
/* Layer 1 — Primitives */
:root {
  --color-blue-600: #0071e3;
  --color-blue-700: #0064cc;
  --color-gray-100: #f5f5f7;
  --color-gray-900: #1d1d1f;

  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;

  --font-size-xs: 12px;
  --font-size-sm: 13px;
  --font-size-base: 15px;
  --font-size-md: 17px;
  --font-size-lg: 19px;
  --font-size-xl: clamp(1.6rem, 4vw, 2.4rem);
  --font-size-2xl: clamp(2.2rem, 6vw, 3.2rem);

  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 18px;
  --radius-pill: 980px;
  --radius-circle: 50%;
}

/* Layer 2 — Semantic (light mode) */
:root {
  --bg: #fff;
  --surface: var(--color-gray-100);
  --border: #d2d2d7;
  --text: var(--color-gray-900);
  --muted: #6e6e73;
  --accent: var(--color-blue-600);
  --accent-hover: var(--color-blue-700);
  --accent-dim: rgba(0, 113, 227, 0.1);
}

/* Dark mode overrides */
[data-theme="dark"] {
  --bg: #000;
  --surface: #1c1c1e;
  --border: #3a3a3c;
  --text: #f5f5f7;
  --muted: #98989d;
  --accent: #2997ff;
  --accent-hover: #147ce5;
  --accent-dim: rgba(41, 151, 255, 0.15);
}
```

**Rules:**
- Never use a raw hex in component styles — always use a semantic token.
- Spacing must use `--space-*` tokens, not magic numbers.
- Add a new primitive before adding a new semantic token.

---

## Typography

- Font stack: `-apple-system, BlinkMacSystemFont, 'SF Pro Text', 'SF Pro Display', 'Helvetica Neue', Arial, sans-serif`
- Base: `font-size: 17px`, `line-height: 1.47059`, `letter-spacing: -0.022em`
- Anti-alias: `-webkit-font-smoothing: antialiased`
- Headings: fluid with `clamp()` — never fixed sizes for display text
- Responsive type scales must be validated at 320px, 768px, and 1280px

---

## Layout Rules

- Max content width: `740px` (or match reference) — always center with `margin: 0 auto`
- Section padding: `80px 22px` desktop, `60px 16px` mobile (`max-width: 480px`)
- Use CSS Grid for 2D layouts, Flexbox for 1D (row/column alignment)
- Never use absolute positioning for layout — only for decorative overlays
- Mobile breakpoints: `480px` (small), `600px` (medium), `768px` (large)

---

## Component Patterns

### Buttons
```css
.btn {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 8px 18px;
  border-radius: var(--radius-pill);
  font-size: var(--font-size-md); font-weight: 400;
  cursor: pointer; text-decoration: none;
  transition: all 0.2s;
  border: none;
  white-space: nowrap;
}
```
- Always provide `:hover`, `:focus-visible`, and `:disabled` states
- Use `<a>` for navigation, `<button>` for actions — never swap them

### Cards
- Background: `var(--surface)`, radius: `var(--radius-lg)`
- Hover: `transform: scale(1.015)` + `box-shadow`
- Transition: `cubic-bezier(0.4, 0, 0.2, 1)` — no linear easing

### Navigation
- Sticky + frosted glass: `backdrop-filter: saturate(180%) blur(20px)`
- Height: `44px`, `z-index: 100`
- Always include `-webkit-backdrop-filter` for Safari

### Forms
- Inputs: `border: 1px solid transparent` default, `var(--accent)` on focus
- Focus ring: `box-shadow: 0 0 0 3px var(--accent-dim)`
- Never remove `outline` without replacing it with an equivalent focus indicator

---

## Recreating a Reference Design — Workflow

1. **Analyze first, code second.** Study spacing, color, typography, and layout rhythm before writing a line.
2. **Extract tokens.** Identify all repeated values (colors, radii, font sizes) and define them as CSS custom properties first.
3. **Build structure (HTML).** Write the full semantic HTML skeleton before adding any CSS.
4. **Global styles.** Reset, body defaults, token definitions.
5. **Layout.** Container, grid, sections.
6. **Components.** Nav → Hero → Sections → Footer.
7. **States.** Hover, focus, active, dark mode.
8. **Responsive.** Adjust layout and type at each breakpoint.
9. **Polish.** Animations, transitions, scroll behaviors.

---

## Animations & Interactions

- Scroll reveal: `IntersectionObserver` on `.fade-in` elements — `opacity: 0 → 1`, `translateY(14px) → 0`
- Transition duration: `0.2s` for micro-interactions, `0.3–0.6s` for layout/reveal
- Always respect `prefers-reduced-motion`:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Dark Mode

- Toggle via `data-theme="dark"` attribute on `<html>`
- Persist preference in `localStorage`
- Default to `localStorage.getItem('theme') || 'light'` (or `prefers-color-scheme` if preferred)
- Never use JavaScript to swap stylesheets — use CSS custom property overrides only

---

## Accessibility Checklist

- [ ] All images have descriptive `alt` text (or `alt=""` for decorative)
- [ ] Buttons/links have visible focus indicators
- [ ] Color contrast ≥ 4.5:1 for body text, ≥ 3:1 for large text (WCAG AA)
- [ ] Interactive elements are keyboard-navigable
- [ ] Forms have associated `<label>` elements
- [ ] Modals/drawers trap focus and are dismissible with Escape
- [ ] Landmark regions (`<nav>`, `<main>`, `<footer>`) present and unique

---

## File Structure

```
index.html          ← entire site: HTML + <style> + <script> in one file
CLAUDE.md           ← this file
assets/
  images/           ← exported PNGs (2x for retina), JPEGs for photos
  icons/            ← SVGs only
```

For multi-page recreations:
```
pages/
  about.html
  pricing.html
shared/
  styles.css        ← only when sharing styles across 3+ pages
```

---

## What NOT To Do

- Do not use inline `style=""` attributes — use classes
- Do not use `!important` — fix specificity instead
- Do not use `px` for font sizes in media queries — use `em`
- Do not use `div` or `span` when a semantic element exists
- Do not introduce JavaScript for anything achievable in pure CSS
- Do not add vendor prefixes beyond `-webkit-` — autoprefixer is not used here
- Do not commit placeholder assets — use CSS backgrounds or SVG data URIs

---

## Quality Bar

Before considering a section complete:
1. Compare side-by-side with the reference at 100% zoom
2. Test at 320px, 768px, 1440px viewport widths
3. Toggle dark mode — check all surfaces, text, borders, and shadows
4. Tab through all interactive elements — focus must always be visible
5. Check Chrome, Firefox, and Safari (especially `backdrop-filter`)

---

Sources:
- [10 UX Best Practices to Follow in 2026](https://uxpilot.ai/blogs/ux-best-practices)
- [CSS in 2026: The new features reshaping frontend development](https://blog.logrocket.com/css-in-2026/)
- [The developer's guide to design tokens and CSS variables](https://penpot.app/blog/the-developers-guide-to-design-tokens-and-css-variables/)
- [Modern Frontend Accessibility: A 2026 Developer's Guide](https://medium.com/design-bootcamp/modern-frontend-accessibility-a-2026-developers-guide-b2de10d01d22)
- [Figma to Code: How to Turn Designs into Pixel-Perfect Websites](https://dev.to/pixel_mosaic/figma-to-code-how-to-turn-designs-into-pixel-perfect-websites-2fo3)
- [Top Web Design Trends for 2026 – Figma](https://www.figma.com/resource-library/web-design-trends/)
