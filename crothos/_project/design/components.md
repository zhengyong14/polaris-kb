# Crothos components

The shared components. Mockups and screens use these and nothing else. How each one looks is in [components.html](components.html); colours, sizes and rules are in [design-rules.md](design-rules.md).

**Status:** `drawn` = on the sheet only. `built` = the Angular component exists, at the path given.

| Component | Use it for | Variants and states | Angular name | Status |
|---|---|---|---|---|
| page-frame | Every page after login: menu, page title, one main button | Desktop, tablet and phone menus; current menu item | `ui-page-frame` | drawn |
| panel | Any group of content | Normal; accent (one per page at most) | `ui-panel` | drawn |
| button | Doing something | Main, second, small (table rows), busy or disabled, focused | `ui-button` | drawn |
| link | Going somewhere | Normal, hover | `ui-link` | drawn |
| input | One line of typed text, a number or a date | Normal, help text, error, disabled | `ui-input` | drawn |
| select | One choice out of a short list | Normal | `ui-select` | drawn |
| checkbox | Yes or no, or several choices | Checked, unchecked | `ui-checkbox` | drawn |
| tabs | Switching views inside one page | Chosen, not chosen; on the page or inside a panel | `ui-tabs` | drawn |
| status-tag | The state of one thing, in a word or two | Good (✓), bad (!), neutral | `ui-status-tag` | drawn |
| alert | A message about the page or something just done | Bad (!), with a link; good (✓) | `ui-alert` | drawn |
| table | Rows to compare | Text left, numbers right; changes in good or bad with ▲ ▼; scrolls sideways when narrow | `ui-table` | drawn |
| progress-bar | How far along, with the numbers beside it | One | `ui-progress-bar` | drawn |
| ring | One share of a whole that matters most on the page | One | `ui-ring` | drawn |
| dialog | Confirming something before it happens | One question, two buttons | `ui-dialog` | drawn |
| empty-page | A page or panel with nothing in it yet | What is missing, and the button that fixes it | `ui-empty-page` | drawn |
