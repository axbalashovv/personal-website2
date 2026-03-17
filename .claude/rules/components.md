---
paths:
  - "**/*.html"
  - "**/*.css"
---

# Component Patterns

## Buttons

```css
.btn {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 8px 18px;
  border-radius: var(--radius-pill);
  font-size: var(--font-size-md); font-weight: 400;
  cursor: pointer; text-decoration: none;
  transition: all 0.2s;
  border: none; white-space: nowrap;
}
```

- Always provide `:hover`, `:focus-visible`, and `:disabled` states
- Use `<a>` for navigation, `<button>` for actions — never swap them

## Cards

- Background: `var(--surface)`, radius: `var(--radius-lg)`
- Hover: `transform: scale(1.015)` + `box-shadow`
- Transition: `cubic-bezier(0.4, 0, 0.2, 1)` — no linear easing

## Navigation

- Sticky + frosted glass: `backdrop-filter: saturate(180%) blur(20px)`
- Height: `44px`, `z-index: 100`
- Always include `-webkit-backdrop-filter` for Safari

## Forms

- Inputs: `border: 1px solid transparent` default, `var(--accent)` on focus
- Focus ring: `box-shadow: 0 0 0 3px var(--accent-dim)`
- Never remove `outline` without replacing it with an equivalent focus indicator
