---
paths:
  - "**/*.html"
  - "**/*.css"
---

# Animations & Interactions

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

# Dark Mode

- Toggle via `data-theme="dark"` attribute on `<html>`
- Persist preference in `localStorage`
- Default to `localStorage.getItem('theme') || 'light'`
- Never use JavaScript to swap stylesheets — use CSS custom property overrides only
