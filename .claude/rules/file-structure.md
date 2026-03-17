# File Structure

Single-page projects:

```
index.html          ← entire site: HTML + <style> + <script> in one file
CLAUDE.md           ← project instructions
.claude/rules/      ← modular rule files
assets/
  images/           ← exported PNGs (2x for retina), JPEGs for photos
  icons/            ← SVGs only
```

Multi-page projects:

```
pages/
  about.html
  pricing.html
shared/
  styles.css        ← only when sharing styles across 3+ pages
```
