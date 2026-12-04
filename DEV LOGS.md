# Dev logs

## 2026-12-04 — Layout, reports, budget, and appearance

- Refined glass styling across cards, navigation, dialogs, buttons, inputs, and upload controls. Added adjustable card opacity and a pointer-following hover light.
- Added per-card height choices: Auto, 260, 360, 480, and 600 px. Height choices save in local storage and `.tite` backups.
- Replaced plain appearance checkboxes with switch controls and the native image picker with a styled upload tile.
- Added Small, Medium, and Wide card size presets. Card order, size, hidden state, and colors save with settings.
- Improved drag placement with a visible target and moving neighboring cards; controls work with pointer input on desktop and mobile.
- Added a separate Week, Month, Year, or Date range filter for the Income, Expenses, and Debt total panels. Descriptions are optional for income and expense records.
- Added **Finish** to close a completed budget month and open the next month. History entries can be edited or marked incomplete; corrections show an edit date.
- Reworked Monthly summary into colored Month A and Month B cards with direct income, expense, and net comparisons.
- Added five font sizes, glass cards, and an optional background image with blur and zoom controls. Uploaded photos are resized before saving.
- Extended `.tite` validation for new settings and closed budget months. Existing backup data continues to load.

## Earlier features

- Income, expense, debt, wallet, goal, and budget tracking with local browser storage.
- Custom wallet transaction types, debt status filters, payment history, and monthly budget completion logs.
- Excel-compatible CSV export, custom date controls, card colors, themes, and `.tite` backup and restore.

## Main functions

- `normalize()` validates and migrates saved data.
- `render()` draws the selected page; `enhanceControls()` and `enhanceCards()` attach date and card controls.
- `ledgerTotalPanel()` calculates a total using its own period filter.
- `budget()` renders the plan, completion controls, and monthly history.
- `summary()` compares two months and groups expenses for the chart.
- `saveFile()` and the file-open handler write and restore `.tite` backups.
