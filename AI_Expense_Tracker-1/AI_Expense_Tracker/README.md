# SpendWise — AI-Assisted Expense Tracker

## Run it
1. Extract `AI_Expense_Tracker.zip`.
2. Open the `AI_Expense_Tracker` folder.
3. Double-click `index.html` to run in a browser.
4. Enter any name and password on the demo login screen.

Alternative: open the folder in VS Code and use the Live Server extension.

## Features
- Responsive dashboard and demo login
- Add, edit, delete expenses
- Smart keyword-based category suggestions
- Food, Transport, Bills, Shopping, Entertainment, Healthcare, Education and Other categories
- Custom categories
- Search and category/month filters
- Monthly budget with 80% warning and over-budget alert
- Monthly bar chart and category doughnut chart
- CSV export
- Browser `localStorage` persistence

## Smart category suggestion
The app uses a transparent keyword rule engine in `app.js` (for example, “lunch” → Food, “metro” → Transport, “electricity” → Bills). This is a local rule-based AI-style suggestion feature, not a trained ML model or cloud AI API. Users can override the suggestion.

## Important demo limitations
Login is a front-end demo gate, not secure authentication. Data is stored in the current browser only and is not encrypted. Do not enter real sensitive financial information. Export CSV to back up records. Clearing browser data removes saved records.

## Project files
- `index.html` — page structure and login/dashboard screens
- `styles.css` — responsive design and styling
- `app.js` — expense logic, smart suggestions, local storage, charts and CSV export
- `README.md` — setup and documentation
