# AGENTS.md

This file provides guidance to Qoder (qoder.com) when working with code in this repository.

## Project Overview

A basic React expense tracker application used for educational purposes. The app tracks income and expenses with categories, displays summary cards, and allows filtering transactions.

**Note:** This project intentionally contains bugs, poor UI, and messy code as part of a learning course.

## Commands

```bash
npm install          # Install dependencies
npm run dev          # Start development server (port 5173)
npm run build        # Build for production
npm run lint         # Run ESLint
npm run preview      # Preview production build
```

## Architecture

- **Framework:** React 19 with Vite
- **Entry Point:** `src/main.jsx` - renders App component
- **Main Component:** `src/App.jsx` - single-file application containing all logic
- **Styling:** Plain CSS (`src/App.css`, `src/index.css`)
- **No backend** - all data stored in component state

### State Management

All state is managed within the App component using `useState`:
- `transactions` array holds all transaction objects
- Form state for adding new transactions (description, amount, type, category)
- Filter state for filtering displayed transactions

### Transaction Structure

```javascript
{
  id: number,
  description: string,
  amount: string,      // Note: stored as string, not number
  type: "income" | "expense",
  category: string,
  date: string         // ISO date format (YYYY-MM-DD)
}
```

### Categories

Available categories: food, housing, utilities, transport, entertainment, salary, other

## ESLint Configuration

Uses flat config (`eslint.config.js`) with:
- `@eslint/js` recommended rules
- `eslint-plugin-react-hooks` for hooks best practices
- `eslint-plugin-react-refresh` for Vite HMR compatibility
- Custom rule: unused variables starting with `[A-Z_]` are allowed

## Key Implementation Details

- Calculations (totalIncome, totalExpenses, balance) computed on every render from transactions array
- Transaction amounts are stored as strings but used in arithmetic operations (implicit coercion)
- No persistent storage - data resets on page refresh
- Single component architecture - no component decomposition
