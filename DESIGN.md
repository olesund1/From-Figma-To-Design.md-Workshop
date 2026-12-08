---
version: alpha
name: AI Upskilling Design System
description: Flat, high-contrast design system with a lavender primary, pill buttons, and 24px rounded cards. Extracted from the Figma file "AI Upskilling - Design System".
colors:
  primary: "#A29AFF"
  on-primary: "#000000"
  secondary: "#000000"
  on-secondary: "#FFFFFF"
  accent: "#785AF2"
  tint: "#DEDBFF"
  highlight: "#FFF400"
  background: "#F7F7F7"
  surface: "#FFFFFF"
  on-surface: "#000000"
typography:
  h1:
    fontFamily: Figtree
    fontSize: 56px
    fontWeight: 800
    letterSpacing: -1.4px
  h2:
    fontFamily: Figtree
    fontSize: 48px
    fontWeight: 800
  title-md:
    fontFamily: Figtree
    fontSize: 18px
    fontWeight: 800
  body-lg:
    fontFamily: Figtree
    fontSize: 18px
    fontWeight: 400
  body-md:
    fontFamily: Figtree
    fontSize: 16px
    fontWeight: 400
  label-md:
    fontFamily: Figtree
    fontSize: 16px
    fontWeight: 600
rounded:
  sm: 6px
  card: 24px
  pill: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.pill}"
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.pill}"
  button-disabled:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.pill}"
  tag:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.on-surface}"
    typography: "{typography.label-md}"
    rounded: "{rounded.pill}"
  card-default:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
    width: 360px
  card-muted:
    backgroundColor: "{colors.background}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
    width: 360px
  card-featured:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.card}"
    padding: "{spacing.lg}"
    width: 360px
  # 4px marker bar; highlight is never a surface fill or text
  card-featured-highlight:
    backgroundColor: "{colors.highlight}"
    height: 4px
  card-title:
    textColor: "{colors.on-surface}"
    typography: "{typography.title-md}"
  card-action:
    textColor: "{colors.accent}"
    typography: "{typography.label-md}"
---

## Overview

Plain, direct and warm. The interface speaks to the reader as "you", uses short sentences and active verbs, and stays calm rather than decorative. Visual energy comes from a single lavender primary and a few saturated accents.

## Colors

The palette is built on a lavender primary with black text, a violet accent for actions and links, and a neutral base of white and light grey.

- **Primary (#A29AFF):** Lavender fill for the single primary action on a view. Always pair it with black text (`on-primary`). White text on this lavender measures about 2.4:1 and fails WCAG AA.
- **Secondary (#000000):** Solid black for the secondary button, with white text (`on-secondary`).
- **Accent (#785AF2):** Violet for action and link text on white surfaces.
- **Tint (#DEDBFF):** Pale lavender for tags and the disabled button fill.
- **Highlight (#FFF400):** Yellow reserved for the 4px featured-card marker bar (`card-featured-highlight`). Use it only as that thin marker, never as a surface fill or as text. Yellow on white fails as body copy; a full yellow background is not part of the system.
- **Background (#F7F7F7):** Page backdrop and the Muted card fill.
- **Surface (#FFFFFF):** Default card fill.
- **On-surface (#000000):** Default text color on any surface.

## Typography

The typeface is **Figtree**, which the file labels a stand-in for Proxima Nova. The tokens use Figtree, so update them if the final brand font changes.

- **Headings:** ExtraBold (800). H1 is 56px with -1.4px tracking; H2 is 48px.
- **Card titles:** 18px ExtraBold (`title-md`).
- **Body:** Regular (400) at 18px for large body and 16px for standard body.
- **Labels, buttons, tags, and links:** SemiBold (600) at 16px.

The file defines no line-height tokens. Button labels use a 32px line box, and card text uses the font's normal line height.

## Layout

The spacing scale runs 4px, 8px, 16px, and 24px. Button padding is 24px horizontal and 4px vertical. Card padding is 24px, and the gap between card content is 16px. Cards are 360px wide in the file.

The file defines no page grid, max width, or breakpoints.

## Elevation & Depth

Depth is flat. The file defines no shadows. Hierarchy comes from tonal contrast: a white `surface` card on the `background` page, or a `background` card for muted content. Featured cards add a 4px yellow `highlight` bar across the top edge.

## Shapes

The shape language is pill-shaped for interactive elements and 24px rounded for cards.

- **Pill (9999px):** Buttons and tags. Brand notes say to use pill buttons consistently and never mix pill and square buttons on one page.
- **Card (24px):** Content cards.
- **Small (6px):** Part of the file's radius scale. No component in the file uses it.

## Voice & Content Strategy

- **Tone of voice:** Plain, direct, and warm. Use short sentences and active verbs. Speak to the reader as "you". Say what something does, not how great it is.
- **Capitalization:** Sentence case for headings, buttons, and labels.

## Components

- **Button:** Pill shape with 24px horizontal and 4px vertical padding (`spacing.lg` and `spacing.xs`), using `label-md`. Three styles:
  - **Primary:** `primary` fill with `on-primary` text.
  - **Secondary:** `secondary` fill with `on-secondary` text.
  - **Disabled:** `tint` fill with `on-surface` text at 60% opacity.
  - Keep one primary button per view.
- **Tag:** Pill shape on a `tint` fill, using `label-md` with 8px horizontal and 4px vertical padding (`spacing.sm` and `spacing.xs`).
- **Card:** 24px radius, 24px padding, 16px gap, 360px wide. Three styles:
  - **Default:** `surface` fill.
  - **Muted:** `background` fill.
  - **Featured:** `surface` fill with a 4px `highlight` bar across the top.
  - Slots, in order: Tag, Title (`title-md`), Body (`body-md`), Action (`label-md` in `accent`).
- **Icons:** Lucide icons at 24px with a 2px stroke, round caps and joins, in the current text color.

## Do's and Don'ts

- Do use black text on lavender buttons.
- Do keep one primary button per view.
- Do use pill buttons and 24px rounded cards consistently.
- Do use yellow only as a 4px marker bar, never as a surface fill or as text.
- Don't put white text on lavender. The contrast is about 2.4:1 and fails WCAG AA.
- Don't mix pill and square buttons on one page.
- Don't use emoji or text glyphs as icons.
- Don't hardcode hex values. Use the tokens.
