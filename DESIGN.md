---
version: alpha
name: obair-lann-monny
description: jonmccon.com portfolio. Warm peach field, near-black ink, one typeface, flat squared controls.
colors:
  primary: "#1c1717"
  ink: "#1c1717"
  ink-muted: "#715b5b"
  ink-subtle: "#8e7171"
  field: "#fae5d1"
  field-light: "#fdf2e8"
  surface: "#f0ede8"
  surface-alt: "#e6e2db"
  link: "#245275"
  dark-field: "#392d2d"
  dark-surface: "#554444"
  dark-ink: "#fdf2e8"
  dark-ink-muted: "#f5cba3"
  dark-link: "#b6d4ea"
typography:
  h1:
    fontFamily: Outfit
    fontSize: 3rem
    fontWeight: 900
    lineHeight: 1.15
  h2:
    fontFamily: Outfit
    fontSize: 2.1rem
    fontWeight: 700
    lineHeight: 1.15
  h3:
    fontFamily: Outfit
    fontSize: 1.3rem
    fontWeight: 600
    lineHeight: 1.15
  body-md:
    fontFamily: Outfit
    fontSize: 1.125rem
    fontWeight: 400
    lineHeight: 1.65
  reading:
    fontFamily: Outfit
    fontSize: 1rem
    fontWeight: 400
    lineHeight: 1.68
  nav:
    fontFamily: Outfit
    fontSize: 0.75rem
    fontWeight: 500
  tag:
    fontFamily: Outfit
    fontSize: 0.8125rem
    fontWeight: 600
  code:
    fontFamily: Space Mono
    fontSize: 0.875rem
rounded:
  sm: 4px
  md: 8px
  button: 0.6rem
spacing:
  xs: 0.5rem
  sm: 1rem
  md: 2rem
  lg: 2.5rem
  gutter: 2rem
components:
  tag-filter:
    backgroundColor: "{colors.field-light}"
    textColor: "{colors.ink}"
    typography: "{typography.tag}"
    rounded: "{rounded.sm}"
    padding: 0.45rem 1rem
  tag-filter-active:
    backgroundColor: "{colors.field-light}"
    textColor: "{colors.link}"
  page:
    backgroundColor: "{colors.field}"
    textColor: "{colors.ink}"
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  chip:
    backgroundColor: "{colors.surface-alt}"
    textColor: "{colors.ink-muted}"
    rounded: "{rounded.sm}"
  panel-dark:
    backgroundColor: "{colors.dark-field}"
    textColor: "{colors.dark-ink}"
  panel-dark-card:
    backgroundColor: "{colors.dark-surface}"
    textColor: "{colors.dark-ink-muted}"
  panel-dark-link:
    backgroundColor: "{colors.dark-field}"
    textColor: "{colors.dark-link}"
  link:
    textColor: "{colors.link}"
---

## Overview

A personal design portfolio: warm, quiet and editorial, not corporate. A peach
field with near-black ink, one typeface, and flat controls. The work is the
content, so the chrome stays out of the way.

Source of truth for these values is `public/css/index.css` and
`public/css/new-colors.css`. If they disagree with this file, the CSS wins and
this file needs updating.

## Colors

Colors come from per-page themes set as a class on `<html>` in `base.njk`.

- **Home and project pages (`theme-home`, `theme-content`):** `field` (#fae5d1)
  background, `ink` (#1c1717) text, `link` (#245275) links.
- **Resume, contact, archive (`theme-resume`, `theme-contact`, `theme-archive`):**
  warm dark field. `dark-field` background, `dark-ink` text, `dark-link` links.
- **Cards and panels:** `surface` (#f0ede8); chips and tags use `surface-alt`.
- Muted and subtle text step down through `ink-muted` then `ink-subtle`. `ink-subtle` (#8e7171) is 3.62:1 on the peach field, below WCAG AA for body text, so use it for decorative or large text only. The linter flags it as unreferenced for that reason.
- There is no dark-mode toggle. The site is light-only, apart from the dark
  page themes above, which are assigned per page type, not per user preference.
- Never use the old Catppuccin purple-gray for text. `--anp-text` maps to
  `--text-color`.
- Use CSS custom properties (`--background-color`, `--surface-color`,
  `--text-color`, ...), never raw hex, in page CSS.

## Typography

One family, **Outfit**, for everything. Weight and size create hierarchy:
900 for h1, 700 for h2, 600 for h3 and tags, 400 for body. Headings sit at
line-height 1.15. Long-form project pages read at 1rem / 1.68 in a 50rem
column. **Space Mono** is for code only. Fonts are self-hosted.

## Layout

Body is centered, max 1400px, with a `clamp(1rem, 4vw, 2rem)` side gutter.
Project grids are two columns with a 2.5rem / 2rem gap. Spacing runs on a
loose rem scale: 0.5, 1, 2, 2.5.

## Elevation & Depth

Flat. Buttons have no gradient and no raised bevel. Pressed state is an inset
shadow (`0 2px 6px rgba(0,0,0,0.14)`) with a 2px downward nudge. Card shadows,
where used, are warm and faint (`rgba(30,25,20,0.10)`).

## Shapes

Squared and small. 4px for tags, chips and filters; 8px for cards; 0.6rem for
primary buttons. Avatars and orbit markers are circles. Avoid large pill radii.

## Motion & Micro-interaction

Short and functional: 120ms ease on hover and press transitions. The homepage
hero is the only expressive motion (orbit chart and typographic ring). Respect
`prefers-reduced-motion` for anything new.

## Voice & Content Strategy

First person, plain, outcome-first. Lead with the measurable result, then the
role and scope. No filler adjectives, no "passionate about". Project blurbs
stay short. Image placement follows the prose that introduces it.

## Components

- **Tag filter** (`.tag-filter-button`): squared, flat, 4px radius. Active state
  is pressed and link-colored.
- **Project card:** thumbnail on top, title, one-line outcome, tags. Square 600px
  thumbnails.
- **NDA overlay:** a protected page leads with a headline, body copy and email
  CTA. The password field is secondary at 60% opacity.

## Do's and Don'ts

- Do use theme tokens so a page can switch themes without edits.
- Do keep one typeface and vary weight.
- Do keep controls flat and squared.
- Don't hardcode hex in page CSS.
- Don't add a dark-mode toggle or a second typeface.
- Don't use `--color-gray-90` as a card background. It maps to the text color.
- Don't use pill radii, heavy drop shadows or gradient buttons.
