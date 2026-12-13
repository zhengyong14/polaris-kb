# Crothos components

The shared components. Mockups and screens use these and nothing else. How each one looks, **what you can pass in** and an example are in [components.html](components.html), and nowhere else; colours, sizes and rules are in [design-rules.md](design-rules.md).

**Status:** `drawn` = on the sheet only. `built` = the Angular component exists, at the path given.

| Component | Group | Use it for | Variants and states | Angular name | Status |
|---|---|---|---|---|---|
| page-frame | Page | Every page after login: menu, page title, one main button | Desktop, tablet and phone menus; current menu item | `ui-page-frame` | drawn |
| panel | Page | Any group of content | Normal; accent (one per page at most) | `ui-panel` | drawn |
| tabs | Page | Switching views inside one page | Chosen, not chosen; on the page or inside a panel | `ui-tabs` | drawn |
| button | Actions and forms | Doing something | Main, second, small (table rows), busy or disabled, focused | `ui-button` | drawn |
| link | Actions and forms | Going somewhere | Normal, hover | `ui-link` | drawn |
| input | Actions and forms | One line of typed text, a number or a date | Normal, help text, error, disabled | `ui-input` | drawn |
| select | Actions and forms | One choice out of a short list | Normal, help text, error, disabled | `ui-select` | drawn |
| checkbox | Actions and forms | Yes or no, or several choices | Checked, unchecked, disabled | `ui-checkbox` | drawn |
| alert | Messages | A message about the page or something just done | Bad (!), with a link; good (✓) | `ui-alert` | drawn |
| dialog | Messages | Confirming something before it happens | One question, two buttons; busy while the answer is saved | `ui-dialog` | drawn |
| empty-page | Messages | A page or panel with nothing in it yet | What is missing, and the button that fixes it | `ui-empty-page` | drawn |
| table | Data | Rows to compare | Text left, numbers right; changes in good or bad with ▲ ▼; scrolls sideways when narrow | `ui-table` | drawn |
| status-tag | Data | The state of one thing, in a word or two | Good (✓), bad (!), neutral | `ui-status-tag` | drawn |
| progress-bar | Data | How far along, with the numbers beside it | One | `ui-progress-bar` | drawn |
| ring | Data | One share of a whole that matters most on the page | One | `ui-ring` | drawn |
