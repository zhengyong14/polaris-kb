# Crothos design rules

The look is **Dusk, plum and coral** (chosen by the owner, 2026-12-13). The values are in [theme.css](theme.css), the components in [components.html](components.html) and their list in [components.md](components.md).

## Colour

| Class name | Colour | Use |
|---|---|---|
| `page` | plum `#1f1530` | Behind everything, inside inputs, and text on accent |
| `panel` | violet `#35264d` | Boxes that hold content |
| `ink` | lavender white `#f0e9fa` | Words and numbers |
| `accent` | coral `#ff9275` | What you click, where you are, and how far along |
| `good` | mint `#7fe0b0` | Up, passed, saved |
| `bad` | rose `#ff5f7e` | Down, failed, form errors |
| `quiet` | softer ink | Help text, table headings |
| `edge` | softer ink | Borders of inputs and outlined buttons |
| `line` | softer ink | Table rows and dividers |
| `soft` | softer ink | Disabled button or input, hover |

- These colours on every page. No feature gets its own.
- At most one panel filled with accent on a page.
- One main (accent) button in each area. Other buttons are outlined.
- `good` and `bad` only show a result. Never use them for a button, a link, a panel or decoration, and never use `accent` to say something failed.
- A sign always goes with them (✓, !, ▲, ▼), because some people can't tell red from green.
- Up is `good` and down is `bad`, the same for US and Bursa. No change is `ink` with no sign.
- Only the change gets the colour. The price or total beside it stays `ink`.
- On a panel filled with accent, everything stays `page`, results too: `good` and `bad` can't be read on coral.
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

## What a component takes

Each component's inputs are on the sheet. The Angular component has exactly those, with the same names.

- The same idea has the same name everywhere: `kind`, `size`, `label`, `heading`, `help`, `error`, `disabled`, `busy`.
- Looks are a fixed choice, such as `good` or `bad`. No component takes a free colour, font or size.
- The component adds the sign (✓, !, ▲, ▼) itself.
- Phone, tablet and desktop are handled inside the component. A page passes nothing for them.
- An input is added when a screen needs it, not in case one might.

## Never

Square-bracket values (`bg-[#123456]`), colours in `style`, `fill` or `stroke`, a second font, or a component that isn't in the catalog. The mockup builder refuses the first two.
