# Eat-N-Split

A bill-splitting application built with React that simplifies managing shared expenses between friends. Add friends, split bills, calculate individual expenses, and keep track of outstanding balances.

## Overview

Eat-N-Split is a simple expense management application designed to make sharing costs easier. Whether you are dining with friends, traveling together, or sharing everyday expenses, the application helps you track payments and calculate who owes whom.

Users can add friends, record bill details, specify individual expenses, and automatically update balances based on who paid the bill.

The application uses Local Storage to preserve friend information and balances, keeping data available even after refreshing the page.

## Features

- **Friend Management:** Add friends with custom names and profile pictures.
- **Friend Selection:** Select and deselect friends to manage individual expenses.
- **Bill Splitting:** Divide expenses based on each person's share of the bill.
- **Flexible Payments:** Specify whether you or your friend paid the entire bill.
- **Automatic Calculations:** Calculate outstanding balances automatically.
- **Balance Tracking:** Identify who owes money and who should receive it.
- **Data Persistence:** Automatically save friends and balances using Local Storage.
- **Interactive Interface:** Update the interface dynamically based on user interactions.

## How It Works

The application calculates balances using three main inputs:

- Total bill amount.
- Your personal expense.
- Who paid the bill.

### Example 1: You Pay the Bill

Suppose you and a friend go to a restaurant.

| Description | Amount |
|---|---:|
| Total bill | €100 |
| Your expense | €40 |
| Friend's expense | €60 |
| Payment responsibility | You |

Since you paid the entire bill, your friend owes you €60.

**Result:** Your balance with that friend increases by €60.

### Example 2: Your Friend Pays the Bill

Using the same expenses, suppose your friend pays the entire bill.

You owe your friend €40.

**Result:** Your balance with that friend decreases by €40.

### Understanding Balances

| Balance | Meaning |
|---|---|
| Positive (+) | Your friend owes you money. |
| Negative (-) | You owe your friend money. |
| Zero (0) | Neither person owes the other anything. |

## Technologies Used

| Technology | Purpose |
|---|---|
| React | User interface development |
| JavaScript (ES6+) | Application logic and calculations |
| CSS3 | Styling and layout |
| React Hooks | State management and side effects |
| Local Storage API | Persistent browser storage |
| HTML5 | Application structure |

## React Concepts Demonstrated

This project provides practical experience with the following React concepts:

- Functional Components
- Component Composition
- Props and State
- `useState`
- `useEffect`
- Event Handling
- Controlled Components
- Conditional Rendering
- List Rendering with `map()`
- Immutable State Updates
- Lifting State Up
- Form Handling and Validation
- Data Persistence with Local Storage

## Data Persistence

Eat-N-Split uses the browser's Local Storage API to preserve the friends list and their balances.

The application uses:

- `localStorage.getItem()` to retrieve saved information.
- `localStorage.setItem()` to store updated information.
- `JSON.parse()` to convert stored JSON into JavaScript objects.
- `JSON.stringify()` to serialize JavaScript objects before saving.

React's `useEffect` synchronizes changes to the friends list with Local Storage.

Data remains available after refreshing the page, but it is stored locally in the current browser and is not synchronized across devices.

## Getting Started

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- npm

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/abtinjsdev/eat-n-split.git
```

**2. Navigate to the project directory**

```bash
cd eat-n-split
```

**3. Install dependencies**

```bash
npm install
```

**4. Start the development server**

Run the development command configured in your `package.json` scripts.

For example:

```bash
npm start
```

The available command depends on your project configuration.

## Project Structure

```text
eat-n-split/
├── public/
├── src/
├── package.json
└── README.md
```

## Current Limitations

- Friend information is stored locally in the browser.
- There is no user authentication or cloud synchronization.
- Expenses are currently managed between two people at a time.
- Individual transaction history is not available.
- Clearing browser storage removes saved application data.

## Future Improvements

Potential features for future development:

- [ ] Transaction History
- [ ] Edit and Remove Friends
- [ ] Group Expense Splitting
- [ ] Multiple Currency Support
- [ ] Expense Categories
- [ ] Payment Settlement Tracking
- [ ] Expense Reports
- [ ] Backend Integration
- [ ] User Authentication
- [ ] Cloud Data Synchronization

## Author

**Abtin Shahrabadi**

Frontend Developer | JavaScript and React

- GitHub: [@abtinjsdev](https://github.com/abtinjsdev)
- Repository: [Eat-N-Split](https://github.com/abtinjsdev/eat-n-split)

---

Developed with React and JavaScript.
