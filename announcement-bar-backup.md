# Removed: top announcement bar (above the navbar)

## Text content
- Pill: "Youth-led"
- Text: "A social innovation forum for young changemakers"
- Place: "Nashik · North Maharashtra, India"
- Link: "See our initiatives →" (points to #initiatives)

## Original HTML (index.html, inside <body>, before the header)
```html
<div class="announcement-bar">
  <span class="announcement-pill"><span class="announcement-dot" aria-hidden="true"></span> Youth-led</span>
  <span>A social innovation forum for young changemakers</span>
  <span class="announcement-divider" aria-hidden="true"></span>
  <span class="announcement-place">Nashik · North Maharashtra, India</span>
  <a class="announcement-link" href="#initiatives">See our initiatives <span aria-hidden="true">→</span></a>
</div>
```

## Original CSS (styles.css)
```css
.announcement-bar { min-height: 42px; display: flex; align-items: center; justify-content: center; flex-wrap: wrap; gap: 8px 12px; padding: 7px max(16px, env(safe-area-inset-right, 0px)) 7px max(16px, env(safe-area-inset-left, 0px)); background: #fff; color: var(--hero-green-deep); font-size: 12px; font-weight: 600; }
.announcement-pill { display: inline-flex; flex-shrink: 0; white-space: nowrap; align-items: center; gap: 7px; padding: 4px 11px 4px 9px; border-radius: 999px; background: #e6f6da; color: var(--hero-green); font-size: 10px; font-weight: 800; letter-spacing: .1em; text-transform: uppercase; }
.announcement-dot { width: 7px; height: 7px; border-radius: 50%; background: var(--hero-green); box-shadow: 0 0 0 3px rgba(31,138,46,.18); }
.announcement-divider { width: 4px; height: 4px; border-radius: 50%; background: var(--lime-pop); }
.announcement-place { color: #4f7a55; }
.announcement-link { display: inline-flex; align-items: center; gap: 6px; padding: 4px 12px; border-radius: 999px; background: var(--sun); color: #10331a; font-size: 11px; font-weight: 800; transition: transform .2s ease; }
.announcement-link:hover { transform: translateY(-1px); }
/* plus responsive rules: */
/* @media (max-width: 1120px)  .announcement-place, .announcement-divider { display: none; } */
/* @media (max-width: 680px)   .announcement-bar { gap: 8px; font-size: 11px; line-height: 1.35; } .announcement-link { display: none; } */
/* @media (max-width: 400px)   .announcement-bar > span:nth-child(2) { display: none; } */
```
