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
- The entire app lives in a single `App` component in `src/App.jsx`: transaction list, add-transaction form, type/category filters, and income/expense/balance summary. All state is local `useState`; there is no persistence, routing, or backend. Transactions are seeded with hardcoded sample data and lost on reload.
- Transaction shape: `{ id, description, amount, type: "income" | "expense", category, date: "YYYY-MM-DD" }`. Categories are a hardcoded array inside `App`.
- Known pitfall: `amount` is stored as a **string** (both in seed data and from the form input), so the `reduce` totals concatenate strings instead of summing numbers.
- Styling is plain CSS: `src/index.css` (global) and `src/App.css` (component).
- ESLint: `no-unused-vars` ignores identifiers starting with an uppercase letter or `_`; react-hooks and react-refresh (Vite) rules are enabled.
