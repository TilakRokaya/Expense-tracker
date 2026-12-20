# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project context

Starter project for a Claude Code course. It is a React 19 + Vite 7 expense tracker that **intentionally** ships with a bug, poor UI, and messy code, which get fixed during the course. Don't assume the existing code reflects intended patterns.

## Commands

```bash
npm install       # install dependencies
npm run dev       # Vite dev server at http://localhost:5173
npm run build     # production build to dist/
npm run preview   # serve the production build
npm run lint      # ESLint (flat config in eslint.config.js)
```

There is no test runner or test suite configured.

## Architecture

- Plain JavaScript/JSX (no TypeScript), ES modules. Entry: `index.html` → `src/main.jsx` → `src/App.jsx`.
- `App` (`src/App.jsx`) owns the `transactions` state and passes it down to its child components, all in `src/`:
  - `Summary.jsx`: takes `transactions`; computes and shows the income, expense, and balance totals.
  - `TransactionForm.jsx`: owns the form field state; builds the new transaction and passes it to `onAdd`.
  - `TransactionList.jsx`: takes `transactions`; owns the type/category filter state and renders the table.
- All state is local `useState`; there is no persistence, routing, or backend. Transactions are seeded with hardcoded sample data in `App` and lost on reload.
- Transaction shape: `{ id, description, amount, type: "income" | "expense", category, date: "YYYY-MM-DD" }`. Categories are a hardcoded array in `src/categories.js`, shared by the form and the list.
- `amount` must be a **number**: `Summary` adds amounts with `reduce`, so a string would concatenate. `TransactionForm` converts the input value with `Number()` on submit.
- Styling is plain CSS: `src/index.css` (global) and `src/App.css` (all components; `.income-amount` and `.expense-amount` are shared by `Summary` and `TransactionList`).
- ESLint: `no-unused-vars` ignores identifiers starting with an uppercase letter or `_`; react-hooks and react-refresh (Vite) rules are enabled.
