# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install       # install dependencies (required before first run)
npm run dev       # start dev server at http://localhost:5173
npm run build     # production build
npm run preview   # preview production build
npm run lint      # run ESLint
```

No test runner is configured.

## Architecture

This is a single-page React 19 app built with Vite. All logic lives in one file: `src/App.jsx`.

**State** (all `useState` in `App`):
- `transactions` — array of `{ id, description, amount, type, category, date }`
- `description`, `amount`, `type`, `category` — controlled inputs for the add form
- `filterType`, `filterCategory` — active filter values for the transaction list

**Data flow**: no backend, no persistence — state resets on page reload. Seed data is hardcoded in the initial `useState` call.

**Known bugs** (intentional — this is a course project):
- `amount` is stored as a string (taken directly from `<input type="number">`), so `reduce` on totals does string concatenation instead of arithmetic for newly added transactions. The seed data amounts are also strings.
- One seed transaction (`id: 4`, "Freelance Work") has `type: "expense"` but `category: "salary"`.

**CSS**: plain CSS in `src/App.css`. The `.delete-btn` class is defined but the delete button is not yet rendered in the table.
