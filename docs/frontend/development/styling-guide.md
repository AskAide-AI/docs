---
title: "Styling Guide"
description: "How styling works in the SPA: theme configuration, color palette, typography, responsive breakpoints, and the common patterns to reuse."
sidebar_position: 160
---

# Styling Guide

> Styling approach and guidelines for the AskAideAI frontend.
> Last Updated: December 6, 2026

---

## Approach

- **Primary:** TailwindCSS utility classes
- **Global Styles:** `/src/index.css`

> **Material UI removed (April 2026).** MUI is no longer used. All components now use Tailwind CSS exclusively.

---

## Theme Configuration

**File:** `tailwind.config.js`

```javascript
export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  // No `dark:` variant: themes are `data-theme` + CSS tokens.
  darkMode: ['variant', '&:not(*)'],
  theme: {
    // The palette is LOCKED to theme tokens.
    colors: {
      transparent: 'transparent', current: 'currentColor', inherit: 'inherit',
      page: 'var(--bg-primary)', surface: 'var(--bg-card)', ink: 'var(--text-primary)',
      muted: 'var(--text-muted)', hair: 'var(--border-color)', accent: 'var(--accent)',
    },
    extend: { /* fonts, radii and shadows point at tokens; see below */ },
  },
};
```

> **The Tailwind palette is locked (since 2026-11-23).** Classes such as `bg-blue-500`, `text-gray-600` and `bg-white` do not exist, so a colour a theme cannot reach cannot be written. The `dark:` variant never matches, and lint bans it and any hard-coded colour. Need a colour? Add a token to every file in `src/styles/themes/` and use `bg-[var(--token)]`. Fonts, radii and shadows in the config also point at tokens in `src/styles/tokens.css` (`font-display`, `font-body`, `font-mono`, `font-brand` for the logo only), so a theme can override them.

---

## Color Palette

### CSS Custom Properties (Design Tokens)

The app uses CSS custom properties for all colors. Each theme sets them in its own file, `src/styles/themes/<id>.css`, under `:root[data-theme="<id>"]`; the same token names exist in every theme, so a screen written with tokens works in all of them.

**Never hard-code a colour.** The default Tailwind colour classes (`bg-blue-500`, `text-gray-800`, `bg-violet-500`, etc.) have been removed from the config and a hard-coded colour is a lint error. Always use CSS variables.

#### Core tokens by theme
| Token | Light | Dark | Notebook | Usage |
|-------|-------|------|----------|-------|
| `--bg-primary` | `#F4F1EA` | `#14140F` | `#F7F8F3` | Page background (painted by `body`) |
| `--bg-card` | `#FBF9F3` | `#211F1A` | `#FFFFFF` | Card backgrounds |
| `--bg-secondary` | `#EDEAE0` | `#1C1C17` | `#EEF0E9` | Secondary surfaces |
| `--accent` | `#2E5D4F` (deep green) | `#8FBFA8` | `#1F47A8` (blue pen) | Primary actions, links, brand colour |
| `--text-primary` | `#1A1D1A` | `#F1EEDF` | `#18202F` | Primary text |
| `--text-secondary` | `#3D4039` | `#CCC9B4` | `#364056` | Secondary text |
| `--text-muted` | `#6B6A62` | `#96938A` | `#5B6475` | Muted text, placeholders |
| `--border-color` | `#D9D4C7` | `#2A2A22` | `#D5DAE2` | Borders, dividers |
| `--danger` | `#A34A3C` | `#D88A7A` | `#C62828` | Error/danger states |
| `--color-success` | `#146C34` | `#4ade80` | `#1B7A3D` | Success states (right answers are green in every theme) |
| `--color-warning` | `#d97706` | `#fbbf24` | `#D97706` | Warning states |
| `--color-info` | `#2563eb` | `#60a5fa` | `#2563EB` | Info states |

Other tokens (accent tints, overlays, on-accent text, brand colours, printed-paper colours) follow the same names in each theme file; a test fails if a theme misses one or a text and background pair drops below a 4.5:1 contrast ratio. Printed pieces (question papers, certificates, school documents) use fixed tokens that are identical in every theme.

### Usage Examples

```jsx
// ✅ Correct — uses CSS variables
<div style={{ backgroundColor: 'var(--bg-card)', color: 'var(--text-primary)' }}>
  Content
</div>

<button style={{ backgroundColor: 'var(--accent)', color: 'var(--bg-card)' }}>
  Primary Action
</button>

<span style={{ color: 'var(--danger)' }}>Error message</span>

// ❌ Wrong — hard-coded colours (not in the palette, and a lint error)
<div className="bg-white text-gray-800">Content</div>
<button className="bg-blue-500 text-white">Action</button>
```

### Semantic Color Mapping
| Old hard-coded class | Use instead (CSS variable) |
|----------------|-------------------|
| `bg-white` | `bg-[var(--bg-card)]` or inline `var(--bg-card)` |
| `bg-gray-50` | `bg-[var(--bg-secondary)]` |
| `text-gray-800` | `text-[var(--text-primary)]` |
| `text-gray-400` | `text-[var(--text-muted)]` |
| `border-gray-200` | `border-[var(--border-color)]` |
| `bg-blue-500`, `bg-violet-500` | `var(--accent)` |
| `text-red-500`, `text-rose-500` | `var(--danger)` |
| `bg-green-100`, `bg-emerald-100` | `var(--color-success-bg)` |
| `text-green-600`, `text-emerald-600` | `var(--color-success)` |

---

## Typography

### Font Family
| Role | Family | Tailwind class | JS constant (`src/constants/fonts.js`) |
|------|--------|----------------|------------------------------|
| Display / headings | Fraunces (Notebook: Kalam, handwriting) | `font-display`, `font-serif` | `serif` |
| Body | Inter Tight | `font-body`, `font-sans` (default) | `sans` |
| Labels, numbers | JetBrains Mono | `font-mono` | `mono` |
| AskAide logo only | Fraunces in every theme | `font-brand` | `brand` |

The fonts are **self-hosted** variable `woff2` files in `public/fonts/` (Fontsource builds, OFL licences in `public/fonts/LICENSES.txt`). `index.html` declares them with `@font-face` and preloads the four latin files, so first visits paint in the final font with no re-draw. The latin-ext files load only when a page uses those glyphs (for example the rupee sign). Don't add a Google Fonts `<link>`: it brings back the late font swap and layout shift.

The font stacks are theme tokens (`--font-display`, `--font-body`, `--font-mono`, `--font-brand` in `src/styles/tokens.css`), and a theme file may override them. **Never write a font name in a component**: use the Tailwind class, the JS constant or `var(--font-*)` (lint: `local/no-font-literal`). Notebook's headings use Kalam (a handwriting font with Latin and Devanagari, OFL licence), which is self-hosted, not preloaded and left out of the offline cache, so only a browser that shows Notebook headings downloads it. Printed pieces keep fixed fonts.

### Text size and touch targets
The smallest text is `--text-floor` (12 px; `text-xs`), and small buttons have a 44 px touch area. A lint warning flags text under 12 px and a test stops the count from growing.

### Font Sizes
| Element | Class | Size |
|---------|-------|------|
| h1 | `text-4xl` | 36px |
| h2 | `text-3xl` | 30px |
| h3 | `text-2xl` | 24px |
| h4 | `text-xl` | 20px |
| Body | `text-base` | 16px |
| Small | `text-sm` | 14px |
| XSmall | `text-xs` | 12px |

---

## Responsive Breakpoints

| Breakpoint | Min Width | Class Prefix |
|------------|-----------|--------------|
| Default | 0px | None |
| sm | 640px | `sm:` |
| md | 768px | `md:` |
| lg | 1024px | `lg:` |
| xl | 1280px | `xl:` |
| 2xl | 1536px | `2xl:` |

### Mobile-First Approach
```jsx
// Mobile-first example
<div className="
  flex flex-col        /* Mobile: stack vertically */
  md:flex-row          /* Tablet+: side by side */
  gap-4
">
  <Card />
  <Card />
</div>
```

### Small Phones (320px)

Design for 320px wide screens too, and check 320, 360, 375 and 412px. The app root clips horizontal overflow, so content that is too wide gets cut off rather than causing a side scroll.

- **Auto-fit grids:** cap the minimum column at the container width, or a 280px column overflows a 320px phone:
  ```jsx
  // ❌ Overflows below 280px of content width
  gridTemplateColumns: 'repeat(auto-fit, minmax(280px, 1fr))'
  // ✅ One full-width column on small phones
  gridTemplateColumns: 'repeat(auto-fit, minmax(min(280px, 100%), 1fr))'
  ```
- **Fixed-width third-party widgets:** Google's sign-in button takes a pixel width. Use `auth/FitGoogleLogin.jsx`, which measures its container, instead of a hard-coded `width="380"`.
- **Tight rows:** use `clamp()` for gaps and padding (e.g. `gap: 'clamp(8px, 3.4vw, 14px)'` in the dashboard streak strip), let titles truncate (`min-w-0` + `truncate`) and keep buttons `shrink-0`.
- **Long labels:** swap to a shorter label below 360px with `min-[360px]:` variants (the result card's "Challenge a friend" / "Challenge on WhatsApp").

---

## Common Patterns

Build screens from the shared components in `src/components/ui` (see the [Component Library](./component-library.md)) instead of styling raw elements. Lint reports a raw `<button>`, `<input>`, `<select>` or `<textarea>` as an error outside `components/ui`. Their looks come from `src/styles/components.css`, as tokens a theme can override, so they work in every theme.

### Card and Buttons
```jsx
import { Button, Card } from '../ui';

<Card>
  {/* Card content */}
  <Button>Save</Button>                          {/* primary */}
  <Button variant="secondary">Cancel</Button>
  <Button variant="danger">Delete</Button>
  <Button loading={saving}>Send</Button>         {/* spinner, ignores a second click */}
</Card>
```
`className` on these components is for layout (margin, width), never colours. Buttons of size `md` and `lg` are at least 44 px tall.

### Form Input
```jsx
import { Field, Input } from '../ui';

<Field label="School name" error={errors.school}>
  <Input placeholder="Enter text..." {...register('school')} />
</Field>
```
`Field` adds the label, hint and error text (with a red border on the control), and forms list every missing field at once and focus the first.

### Tokens in your own markup
When no component fits, use tokens, either inline or as arbitrary values:
```jsx
<span className="text-sm text-[var(--danger)]">Error message here</span>
<div className="bg-[var(--bg-card)] border border-[var(--border-color)] rounded-card shadow-card p-6">…</div>
```

### Page background
`body` paints the page: `--bg-primary` plus `--page-pattern` (`none` in Light and Dark, ruled paper in Notebook). A page root paints **no background** (it sits inside a padded wrapper, so a pattern painted there would start 16 px in and `body` would paint a second copy beside it). Use the `.page-surface` class only for something that covers the page, such as a `fixed inset-0` overlay; small inner boxes keep `bg-[var(--bg-primary)]`. Lint: `local/page-surface`.

---

## Themes and Dark Mode

Dark mode is one of three themes (Light, Dark and Notebook), chosen with the `ThemeContext` provider in `src/contexts/ThemeContext.jsx`.

### How It Works
- `ThemeContext` puts the chosen theme on `<html data-theme="…">` and sets the browser-bar colour; there is no `.dark` / `.light` class any more
- The tokens in `src/styles/themes/<id>.css` override each other per theme
- All components use CSS variables, so every theme works without per-theme code
- Persisted in `localStorage`; a pre-paint script in `index.html` applies it before first paint

### Rules
1. **Never hard-code a colour or a font**: lint fails on both
2. **Always use CSS variables**: `var(--accent)`, `var(--bg-card)`, `var(--font-display)`, etc.
3. **Use inline `style` or `bg-[var(--token)]`** when Tailwind has no class for a token
4. **Use Tailwind for layout, spacing and typography**: those don't need theme variants
5. On prerendered pages, do not branch on the theme in JavaScript for a toggle (it breaks hydration): use `NextThemeIcon` and `NextThemeLabel` from `src/theme/NextThemeHint.jsx`. Libraries that need real colour strings (the tour, charts) use `useThemeTokens()`

### Themes

The list of themes lives in one place, `src/theme/themes.js` (currently **Light, Dark and Notebook**). Settings, every theme toggle, `ThemeContext` and the pre-paint script in `index.html` all follow it. Each theme has one CSS file, `src/styles/themes/<id>.css`, that sets the colour tokens under `:root[data-theme="<id>"]`. Adding a theme means adding an entry to the list and one CSS file; a test fails if the two disagree, a token is missing, or a text and background pair drops below a 4.5:1 contrast ratio. Non-colour tokens (radius, shadow, font stacks) live in `src/styles/tokens.css`, and component tokens in `src/styles/components.css`. A theme file may override any key defined in `tokens.css`, and the page background through `--page-pattern`.

**Notebook** (added 2026-11-25) is a school copy: white paper, blue-pen accent, red for mistakes, highlighter yellow as the second colour (a fill, never text) and right answers still green. It paints faint blue rules every 32 px and one red margin line behind the page (the line sits 10 px from the left edge on phones, 24 px from 768 px and 48 px from 1280 px, and is dropped when printing), and uses Kalam for headings. The one-tap toggle goes Light, Dark, Notebook.

### Checking Themes
When building a component, check it in all three themes (`npm run smoke:theme` walks every theme on the public pages). If you see white text on a white background or colours that look wrong, a colour came from outside the tokens.

---

## ~~Material UI Integration~~ (Removed)

MUI has been fully removed. Use the shared components instead:

| Was MUI | Now |
|---------|-----|
| `<Button variant="contained">` | `<Button>` from `components/ui` |
| `<TextField label="...">` | `<Field label="..."><Input /></Field>` |
| `<CircularProgress>` | `<Spinner />` |
| `<Alert severity="error">` | A box styled with `--danger`, `--danger-bg` tokens |
| `<Chip label="...">` | `<Badge>` |
| `<Checkbox>` | `<Checkbox />` |

---

## Global Styles

**Files:** `/src/index.css`, `/src/styles/tokens.css`, `/src/styles/components.css`, `/src/styles/themes/*.css`

`index.css` contains:
- Tailwind imports (`tailwindcss/base`, `components`, `utilities`) with `styles/components.css` before the utilities
- Global resets
- Custom utility classes
- Animation definitions

---

## Animation Classes

`index.css` defines a few ready-made animation classes; Tailwind's config adds `animate-fade-up`, `animate-fade-in`, `animate-shimmer-slide` and `animate-ticker`.

```jsx
<div className="animate-fade-in-up">…</div>   {/* fade in while sliding up */}
<div className="animate-scale-up">…</div>
<div className="shimmer">…</div>              {/* loading skeleton */}
```

All animations and transitions are cut to near zero when the user prefers reduced motion.

---

## Component Styling Checklist

- [ ] Responsive on all breakpoints (mobile, tablet, desktop)
- [ ] Hover/focus states defined
- [ ] Loading states styled
- [ ] Error states styled
- [ ] Disabled states styled
- [ ] Works in all three themes (colours from CSS variables only)
- [ ] Text at least 12 px and touch targets at least 44 px
- [ ] Accessible color contrast (WCAG AA)

---

*Document maintained by AskAideAI Development Team*
