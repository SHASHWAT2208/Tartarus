# TARTARUS Design Tokens

## Foundations

- Off-white paper surfaces
- Ink-black text and structure
- Crimson primary accent
- Cherry-blossom and wave details
- Warm charcoal night mode
- Red stamp-style status badges
- Sliding paper-panel navigation

## Colours

| Token | Light | Night | Use |
|---|---|---|---|
| `paper` | `#F3EDDF` | `#171716` | Page background |
| `paper-raised` | `#FFFAF0` | `#23211E` | Panels and cards |
| `ink` | `#17130F` | `#F3EDDF` | Primary text |
| `ink-muted` | `#766B5D` | `#ABA18F` | Secondary text |
| `accent` | `#9D1D25` | `#C63B43` | Primary action and findings |
| `line` | `#D8CDB8` | `#3A352F` | Borders and dividers |
| `success` | `#27654D` | `#78A88F` | Found state |
| `warning` | `#9A6722` | `#C79A54` | Running state |
| `error` | `#7D1820` | `#D85A62` | Error and timeout state |

## Typography

| Role | Typeface | Size / line-height |
|---|---|---|
| Display | Georgia / Shippori Mincho | 52 / 54 px; 44 / 46 px; 36 / 40 px |
| Body | Inter / system sans-serif | 16 / 26 px |
| Label | Inter / system sans-serif | 11 / 16 px, uppercase, 2 px tracking |
| Data | JetBrains Mono / monospace | 11 / 18 px |

## Spacing

`4`, `8`, `12`, `16`, `20`, `24`, `28`, `32`, `44`, `52` px.

## Radius

`2 px` stamps, `6 px` controls, `8 px` mobile cards, `10 px` desktop cards, `50%` circular elements.

## Layout

- Desktop canvas: `1440 × 900 px`, 44 px horizontal inset
- Mobile canvas: `390 × 844 px`, 18 px horizontal inset
- Desktop grid: 12 columns, 24 px gutter
- Mobile grid: 1 column, 16 px gutter

## Tool Card States

| State | Badge | Surface treatment |
|---|---|---|
| Running | Amber | Progress line and activity label |
| Found | Crimson | Raised result card |
| Nothing | Muted | Neutral card |
| Error | Dark red | Error border and badge |
| Timeout | Amber/dark red | Timeout badge and retry action |

## Accessibility

Text and control combinations target WCAG AA. Crimson is used with ink text or white text where required. Controls include visible text or accessible labels.
