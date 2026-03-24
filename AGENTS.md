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
- **Styling:** Plain CSS (`src/App.css`, `src/index.css`)
- **No backend** - all data stored in component state

### Component Structure

```
App (root component, manages shared transactions state)
├── Summary (displays income/expenses/balance cards)
├── TransactionForm (form for adding new transactions)
└── TransactionList (table with filtering controls)
```

**Component Responsibilities:**
- `App.jsx` - Manages the `transactions` array state and provides callback to child components
- `Summary.jsx` - Calculates and displays totals (totalIncome, totalExpenses, balance) from transactions prop
- `TransactionForm.jsx` - Manages local form state (description, amount, type, category), calls onAddTransaction callback
- `TransactionList.jsx` - Manages local filter state (filterType, filterCategory), displays filtered transactions

### State Management

State is distributed across components:
- **App:** `transactions` array (shared data)
- **TransactionForm:** Form input state (description, amount, type, category)
- **TransactionList:** Filter state (filterType, filterCategory)
- **Summary:** No state, calculates values from props

### Transaction Structure

```javascript
{
  id: number,
  description: string,
  amount: number,      // Stored as number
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

- Calculations (totalIncome, totalExpenses, balance) are performed in Summary component on every render
- Transaction amounts are stored as numbers
- No persistent storage - data resets on page refresh
- Component decomposition: form and list manage their own local state, App manages shared transactions array
