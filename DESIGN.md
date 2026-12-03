---
name: Zeynel Yıldırım — Portfolio
description: A coastal, ledger-like personal site that lets hard numbers and a single serif face carry the credibility
colors:
  paper: "#91c6bc"
  surface: "#f6f3c2"
  sunken: "rgb(246 243 194 / 0.5)"
  ink: "#1a2b28"
  ink-soft: "#33504a"
  rule: "rgb(26 43 40 / 0.25)"
  accent: "#0c4f52"
  accent-strong: "#073b3e"
  accent-soft: "#4b9da9"
  on-accent: "#f6f3c2"
  contact: "#90ee90"
  footer-bg: "#4b9da9"
typography:
  display:
    fontFamily: "GFS Didot, Georgia, Times New Roman, serif"
    fontSize: "clamp(2.9rem, 8.2vw, 5.4rem)"
    fontWeight: 700
    lineHeight: 0.92
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "GFS Didot, Georgia, Times New Roman, serif"
    fontSize: "clamp(1.6rem, 3.4vw, 2.4rem)"
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: "-0.025em"
  title:
    fontFamily: "GFS Didot, Georgia, Times New Roman, serif"
    fontSize: "clamp(1.4rem, 2.6vw, 1.9rem)"
    fontWeight: 700
    lineHeight: 1.05
  body:
    fontFamily: "GFS Didot, Georgia, Times New Roman, serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "GFS Didot, Georgia, Times New Roman, serif"
    fontSize: "0.8125rem"
    fontWeight: 500
    letterSpacing: "0.02em"
rounded:
  sm: "6px"
  md: "12px"
spacing:
  1: "0.25rem"
  2: "0.5rem"
  3: "0.75rem"
  4: "1rem"
  6: "1.5rem"
  8: "2rem"
  12: "3rem"
  16: "4rem"
  24: "6rem"
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.sm}"
    padding: "0.7rem 1.35rem"
  button-primary-hover:
    backgroundColor: "{colors.accent-strong}"
  button-quiet:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "0.7rem 1.35rem"
  card:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "clamp(1.5rem, 3vw, 2.25rem)"
  chip-tag:
    backgroundColor: "{colors.sunken}"
    textColor: "{colors.ink-soft}"
    rounded: "{rounded.sm}"
    padding: "0.28rem 0.55rem"
---

# Design System: Zeynel Yıldırım — Portfolio

## Overview

**Creative North Star: "The Coastal Ledger"**

A calm, sea-glass palette (sea, cream, deep-sea, spring) carries a running ledger of
verifiable facts — exam rank, CGPA, dated roles, linked repos. The system doesn't
decorate; it lets one serif typeface and a handful of hairline rules do the entire job
of hierarchy, so the numbers and links stay the loudest thing on the page. There is one
light theme, no dark mode, and the palette, type, and layout are the same from the hero
through the footer.

Visual rejections already made in code: no drop shadows except the single hero portrait
(everything else signals state with a border-color change, not elevation), no secondary
typeface (labels and headlines are the same serif, resized and re-spaced rather than
swapped), and no dark mode.

**Key Characteristics:**
- One typeface, two radii, one accent hue — restraint is structural, not decorative.
- Numbers and links are the only elements allowed the accent color at rest.
- Flat surfaces that respond to hover with a border-color shift, never a shadow.
- A deliberate three-layer token stack (raw hues → semantic roles → component use) that
  keeps every section visually identical in material.

## Colors

A cool, coastal palette: sea-green backgrounds, warm cream surfaces, and a single deep
teal accent repeated identically in every section.

### Primary
- **Sea** (`#91c6bc`, token `paper`): the base page background in every section except
  the alternating bands.
- **Deep Teal** (`#0c4f52`, token `accent`): the only accent color on the page — links,
  record figures, nav mark, decorative rules. Used identically everywhere; never a
  second accent hue.
- **Deep Teal, Pressed** (`#073b3e`, token `accent-strong`): primary-button hover state
  only.

### Secondary
- **Deep Sea** (`#4b9da9`, tokens `accent-soft` / `footer-bg`): the hero's decorative
  offset block and the footer background — a cooler, lighter relative of the accent that
  never appears as text or links.

### Tertiary
- **Spring** (`#90ee90`, token `contact`): reserved for the closing/contact band only —
  the one section that breaks from the sea/cream pairing to signal "the page is asking
  you to act."

### Neutral
- **Cream** (`#f6f3c2`, token `surface`): alternating band background (record, projects,
  toolkit) and the text color placed on the accent (`on-accent`).
- **Cream, Sunken** (`rgb(246 243 194 / 0.5)`, token `sunken`): tag chips and the
  playground tile placeholder background.
- **Ink** (`#1a2b28`, token `ink`): primary text and headings.
- **Ink, Soft** (`#33504a`, token `ink-soft`): secondary text — labels, dates, captions,
  card body copy.
- **Rule** (`rgb(26 43 40 / 0.25)`, token `rule`): every hairline divider and card
  border on the page.

### Named Rules
**The One Accent Rule.** Exactly one accent hue (`accent` / `accent-strong`) exists, and
it is used identically in every section — there is no per-section or per-component
palette variation.

**The Alternating Band Rule.** Sections alternate between `paper` (sea) and `surface`
(cream) backgrounds to separate bands without borders or shadows; the `rule` hairline is
reserved for internal dividers within a band.

## Typography

**Display/Body/Label Font:** GFS Didot (fallback: Georgia, Times New Roman, serif) — one
family for every role on the page.

**Character:** A single serif face stretched and re-spaced via its optical width axis
(`font-variation-settings: "wdth"`) instead of switching typefaces — headlines run wider
and tighter in letter-spacing, labels run normal-width with looser spacing. The effect
reads as one editorial voice at every size, never a display/body mismatch.

### Hierarchy
- **Display** (700, `clamp(2.9rem, 8.2vw, 5.4rem)`, line-height 0.92, `wdth 118`): the
  hero name only.
- **Headline** (700, `clamp(1.6rem, 3.4vw, 2.4rem)`, line-height 1.05, `wdth 112`):
  section titles (`h2`).
- **Title** (700, `clamp(1.4rem, 2.6vw, 1.9rem)`, `wdth 106`): project card titles (`h3`).
- **Body** (400, `1.0625rem`, line-height 1.6): running copy, capped at `64ch`
  (`--measure`).
- **Label** (500, `0.8125rem`–`0.875rem`, letter-spacing `0.01–0.04em`): nav mark, dates,
  record figures, card metadata, tags. Record figures additionally use
  `font-variant-numeric: tabular-nums` and tight negative tracking (`-0.04em`) to read as
  a ledger, not prose.

### Named Rules
**The One Typeface Rule.** Display and label roles never switch family; hierarchy comes
only from size, weight, width-axis, and letter-spacing.

## Layout

A single `--shell` container (max-width `1180px`, fluid inline padding
`clamp(1.25rem, 5vw, 3rem)`) holds every section. Vertical rhythm comes from `.band`
(`padding-block: clamp(3.5rem, 9vw, 7rem)`), so sections breathe at the same rate
regardless of content density.

Per-section grids are bespoke and content-driven rather than a single repeated grid:
- **Record band**: four-up `1.5fr 1fr 1fr 1fr` strip with `rule` dividers between cells;
  the first (national rank) cell gets a visibly larger figure size.
- **Experience rail**: two-column `210px 1fr` rows (date/place, then role) separated by
  top-border hairlines, collapsing to one column under 700px.
- **Projects**: a 12-column grid where cards span 12, 7, or 5 columns depending on
  content weight (lead project full-width, others paired), collapsing to full-width cards
  under 860px.
- **Playground**: a 5-up tile grid stepping down to 3-up at 900px and 2-up at 560px.
- **Toolkit**: two-column `130px 1fr` label/value rows, collapsing to one column under
  520px.

The spacing scale (`--space-1` through `--space-24`, i.e. 4px–96px) is used consistently
for gaps and padding rather than one-off values.

## Elevation & Depth

Flat by design. The only `box-shadow` in the system is the hero portrait
(`0 1px 2px rgb(26 43 40 / 0.08), 0 12px 28px -18px rgb(26 43 40 / 0.45)`); every other
interactive surface (cards, playground tiles, nav CTA) signals hover/focus with a
border-color shift to `accent`, never a shadow or lift.

### Shadow Vocabulary
- **Portrait lift** (`box-shadow: 0 1px 2px rgb(26 43 40 / 0.08), 0 12px 28px -18px rgb(26 43 40 / 0.45)`):
  the hero photo only.

### Named Rules
**The Single Shadow Rule.** One shadow exists in the whole system, reserved for the hero
portrait. Every other surface stays flat and signals state through `border-color` alone.

## Shapes

Two radii, assigned by role rather than by component size: `--radius` (12px) for
surfaces and media — cards, the hero photo, playground tiles, the hero's decorative
offset block — and `--radius-chip` (6px) for interactive chips — buttons, the nav CTA,
and tags. Borders are always the 1px `rule` hairline; there is no border-width variation.

### Named Rules
**The Two Radii Rule.** 12px for anything you look at (surfaces, media); 6px for
anything you click or that reads as a small label (buttons, chips, nav CTA). No other
radius value appears anywhere in the system.

## Components

### Buttons
- **Shape:** 6px radius (`--radius-chip`), 1px border (transparent on primary, `rule` on
  quiet).
- **Primary:** `accent` background, `on-accent` (cream) text, `0.7rem 1.35rem` padding.
- **Hover / Focus:** primary darkens to `accent-strong`; quiet's border and text shift to
  `accent`. Active state nudges the button down 1px (`translateY(1px)`), no scale change.
- **Quiet (secondary):** transparent background, `rule` border, `ink` text — used for
  secondary actions (e.g. "Email me") next to a primary CTA.

### Chips / Tags
- **Style:** `sunken` (cream, 50% alpha) background, `ink-soft` text, 6px radius, mono
  label type, no border.
- **State:** static display only — tags are informational (tech stack), not
  interactive/selectable.

### Cards / Containers
- **Corner Style:** 12px radius.
- **Background:** `paper` (sea) on surface-colored bands, creating a subtle band/card
  contrast without a border weight change.
- **Shadow Strategy:** none at rest or hover; see Elevation & Depth.
- **Border:** 1px `rule` hairline at rest, shifts to `accent` on hover.
- **Internal Padding:** `clamp(1.5rem, 3vw, 2.25rem)`.

### Navigation
- **Style:** sticky top bar, 68px tall, translucent `paper` background with
  `backdrop-filter: blur(10px)`; gains a bottom hairline only once the page has scrolled
  past the top (`[data-stuck="true"]`).
- **Typography:** mono-style label type for the wordmark and links.
- **States:** links go from `ink-soft` to `ink` on hover; the Resume CTA is a bordered
  chip that gains an `accent` border and text color on hover.
- **Mobile:** below 640px, secondary nav links hide; only the Resume CTA stays visible.

### Signature Component: the Record Strip
The four-up `record-grid` is the page's one deliberately loud moment: large tabular-num
figures in `accent`, each cell separated by a hairline, first cell sized up to read as
the headline fact (national exam rank). Everywhere else on the page, figures and type
stay restrained — this is the one place the system lets a number be bigger than a
heading.

## Do's and Don'ts

### Do:
- **Do** keep the accent color to one hue (`accent` / `accent-strong`) across the whole
  page — no per-section recoloring.
- **Do** signal hover/focus on cards, tiles, and chips with a `border-color` shift to
  `accent`, not a shadow or scale transform.
- **Do** use the 12px/6px radius split by role (surface/media vs. interactive chip), not
  by component size.
- **Do** keep record/stat figures in the mono-styled, tabular-num treatment so they read
  as a ledger, not as prose.
- **Do** respect `prefers-reduced-motion` for the entrance (`lift`) and scroll-reveal
  (`data-reveal`) animations — both are already gated on it.

### Don't:
- **Don't** introduce a second typeface for display or label roles; vary width-axis,
  weight, size, and letter-spacing instead.
- **Don't** add drop shadows to cards, tiles, or buttons — the hero portrait is the one
  exception, not a precedent.
- **Don't** add a dark mode or a second light theme; this is a single committed palette.
- **Don't** introduce a second accent hue, even for a "success" or "warning" state —
  reach for weight, size, or the existing `ink-soft` instead.
