---
paths:
  - "**/*.html"
  - "**/*.css"
---

# Core Philosophy

- **Fidelity first.** Every spacing, color, font weight, and radius must match the reference design exactly. Never eyeball — use precise values.
- **Semantic over div-soup.** Use the right HTML element for the right job (`<nav>`, `<main>`, `<section>`, `<article>`, `<header>`, `<footer>`, `<button>`, etc.).
- **CSS custom properties everywhere.** Never hardcode a raw color, size, or spacing value outside of `:root`. Everything goes through tokens.
- **No unnecessary abstractions.** Three similar CSS rules are better than a premature utility class. Don't invent a system when a rule suffices.
- **Accessible by default.** Semantic HTML + proper ARIA only where native semantics fall short. WCAG 2.2 AA minimum.

# What NOT To Do

- Do not use inline `style=""` attributes — use classes
- Do not use `!important` — fix specificity instead
- Do not use `px` for font sizes in media queries — use `em`
- Do not use `div` or `span` when a semantic element exists
- Do not introduce JavaScript for anything achievable in pure CSS
- Do not add vendor prefixes beyond `-webkit-` — autoprefixer is not used here
- Do not commit placeholder assets — use CSS backgrounds or SVG data URIs
