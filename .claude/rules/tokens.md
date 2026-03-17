---
paths:
  - "**/*.html"
  - "**/*.css"
---

# Design Token System

Define all tokens on `:root`. Use a 3-layer model:

```css
/* Layer 1 — Primitives */
:root {
  --color-blue-600: #0071e3;
  --color-blue-700: #0064cc;
  --color-gray-100: #f5f5f7;
  --color-gray-900: #1d1d1f;

  --space-1: 4px;  --space-2: 8px;   --space-3: 12px; --space-4: 16px;
  --space-6: 24px; --space-8: 32px;  --space-12: 48px;
  --space-16: 64px; --space-20: 80px;

  --font-size-xs: 12px; --font-size-sm: 13px; --font-size-base: 15px;
  --font-size-md: 17px; --font-size-lg: 19px;
  --font-size-xl: clamp(1.6rem, 4vw, 2.4rem);
  --font-size-2xl: clamp(2.2rem, 6vw, 3.2rem);

  --radius-sm: 8px; --radius-md: 12px; --radius-lg: 18px;
  --radius-pill: 980px; --radius-circle: 50%;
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

/* Layer 3 — Dark mode overrides */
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

## Token Rules

- Never use a raw hex in component styles — always reference a semantic token.
- Spacing must use `--space-*` tokens, not magic numbers.
- Add a new primitive before adding a new semantic token.
