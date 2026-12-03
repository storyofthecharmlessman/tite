[Uploading README.md…]()
# TITE

TITE is a single-file personal money tracker. It runs in the browser from `index.html` and stores data on the current device.

## Start

Open `index.html` in a modern browser. No build step, server, or account is required.

## What it does

- Track income, expenses, debts, wallet transactions, savings goals, and a monthly budget.
- Filter records and compare income and expenses across two months.
- Check off budget items, finish a month, and review or correct monthly history.
- Arrange, resize, hide, and recolor cards. Choose font size, display mode, glass cards, and a background photo.
- Export a page as an Excel-compatible CSV file.

## Save and restore

Changes save automatically in this browser. Use **Save .tite** to make a portable backup, then **Open .tite** to restore it. The backup includes records, budget history, layout, colors, settings, and the background photo. Opening a backup replaces the current browser data.

The `.tite` format is encoded JSON, not encrypted. Keep backups somewhere private.

## Repository files

- `index.html` — complete app: markup, styles, and JavaScript.
- `DEV LOGS.md` — short record of features and implementation changes.
- `feedback.md` — product feedback used to guide updates.
