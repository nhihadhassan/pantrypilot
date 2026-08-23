# PantryPilot

**Live demo:** https://pantrypilot-six.vercel.app

A local-first pantry, meal, and shopping planner for reducing food waste and planning around what you already own.

## Features

- Track pantry items with quantity, unit, category, and expiration date
- Plan meals with ingredient lists
- Generate a shopping list from planned meals and low-stock items
- Export and import JSON data


## Stack

Plain HTML, CSS and vanilla JavaScript in a single `index.html` — no framework, no build
step, no dependencies. Open the file and it runs.

## Running locally

```bash
git clone https://github.com/nhihadhassan/pantrypilot.git
cd pantrypilot
open index.html          # or: python3 -m http.server 8000
```

There is nothing to install and nothing to configure.

## Why local-first

All state lives in the browser's `localStorage`. There is no account, no server and no
network call, so pantry and meal planning data never leaves the machine it was entered on. The
trade-off is deliberate: data is per-browser, so the JSON export is the backup and the
way to move between devices.

## Licence

Released under the [MIT License](LICENSE).
