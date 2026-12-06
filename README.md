# Motorpool

A local-first hub for the vehicles you own (the Garage) and the next car you're shopping for (the Car Build). Plain
static files served by GitHub Pages: https://jazz-h.github.io/MotorPool/. No build step; data stays in the browser
unless you sign in. See `CLAUDE.md` for its purpose and `BACKLOG.md` for what's next.

## Development setup

The app needs nothing installed. `package.json` holds dev tools only (nothing in it ships):

- Prettier 3.10.2 with its defaults (`.prettierrc.json` is `{}`), Husky 9.1.7 and lint-staged 17.6.3, pinned exactly.
- Node 22.22.1 or later (lint-staged 17 needs it).

Once per clone, run `npm ci` (not `npm install`, which can rewrite the lockfile). It installs the tools and turns on
the pre-commit hook, which formats the files you stage.

- `npm run format` formats the whole repo; `npm run format:check` checks it.
- `npm run check` checks that every tag in `index.html` is closed (`scripts/check-html.mjs`).

To preview the app, serve the folder with any static server, e.g. `python3 -m http.server`, and open
http://localhost:8000/.
