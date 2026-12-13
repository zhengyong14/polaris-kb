# Crothos design rules

The look is **Dusk, plum and coral** (chosen by the owner, 2026-12-13). The values are in [theme.css](theme.css), the components in [components.html](components.html) and their list in [components.md](components.md).

## Colour

| Class name | Colour | Use |
|---|---|---|
| `page` | plum `#1f1530` | Behind everything, inside inputs, and text on accent |
| `panel` | violet `#35264d` | Boxes that hold content |
| `ink` | lavender white `#f0e9fa` | Words and numbers |
| `accent` | coral `#ff9275` | What you click, and what needs you |
| `quiet` | softer ink | Help text, table headings |
| `edge` | softer ink | Borders of inputs and outlined buttons |
| `line` | softer ink | Table rows and dividers |
| `soft` | softer ink | "Passed" tag, disabled button |

- These four colours on every page. No feature gets its own.
- At most one panel filled with accent on a page.
- One main (accent) button in each area. Other buttons are outlined.
- Good and bad are told by a word and a sign (✓, !, ▲, ▼), never by red and green.
- Text reads at 4.5:1 or better against what is behind it.
- Dark only.

## Type

Sora everywhere.

| Class | Size | Use |
|---|---|---|
| `text-figure` | 44 | One big number in a panel |
| `text-title` | 36 | Page title. On a phone, `text-title-phone` (28) |
| `text-heading` | 20 | Panel heading |
| `text-body` | 16 | Everything else |
| `text-small` | 14 | Help text, table headings, tags. Nothing smaller |

Numbers in columns use `tabular-nums`.

## Shape and space

- Corners: `rounded-panel` for panels, `rounded-control` for anything you click or type in, `rounded-tick` for checkboxes, `rounded-full` for tags.
- Panels sit flat: no shadows, no gradients, no panel inside a panel.
- Space: 8, 12, 16, 20, 28 or 36 (Tailwind 2, 3, 4, 5, 7, 9). 20 between panels, 28 inside them (20 on a phone).
- Buttons and inputs are 48 high (`min-h-12`). Nothing you tap is under 44 (`min-h-11`).

## Screen sizes

| | Width | Menu |
|---|---|---|
| Phone | under 768 | Bottom bar, at most five items, the last is "More" |
| Tablet (`tablet:`) | 768 to 1023 | Along the top |
| Desktop (`desktop:`) | 1024 and up | Down the left side |

Draw the phone first and add to it with `tablet:` and `desktop:`.

## Never

Square-bracket values (`bg-[#123456]`), colours in `style`, `fill` or `stroke`, a second font, or a component that isn't in the catalog. The mockup builder refuses the first two.
