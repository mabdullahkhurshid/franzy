# Franzy: Personal Finance Dashboard and Expense Tracker in Python

**Upload a bank statement and see where your money goes.** Franzy is a personal finance dashboard built with Python, Streamlit, Pandas and Plotly. It reads a CSV bank statement, sorts every expense into a category, totals each one and draws a chart. When you correct a category, Franzy saves the merchant as a rule for next time.

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Pandas](https://img.shields.io/badge/Pandas-data-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Plotly](https://img.shields.io/badge/Plotly-charts-3F4F75?logo=plotly&logoColor=white)](https://plotly.com/python/)
[![License: MIT](https://img.shields.io/badge/license-MIT-2EA44F)](#12-license)

![Animated demo of the Franzy expense tracker: uploading a bank statement CSV, adding a Groceries category, recategorising a transaction, then viewing category totals, a pie chart and total payments](assets/franzy-demo.gif)

**Highlights**

- Upload a bank statement as a CSV file, with no bank login needed
- Expenses are sorted into categories by merchant name
- Change a category in the table and Franzy saves the rule
- Add as many categories as you like
- Category totals and an interactive pie chart
- Separate view for money received
- Runs on your own computer, with no database and no account

---

## Contents

1. [Why Franzy](#1-why-franzy)
2. [Screenshots](#2-screenshots)
3. [Features](#3-features)
4. [How it works](#4-how-it-works)
5. [Technology stack](#5-technology-stack)
6. [Getting started](#6-getting-started)
7. [Using the app](#7-using-the-app)
8. [CSV format](#8-csv-format)
9. [Category rules](#9-category-rules)
10. [Project structure](#10-project-structure)
11. [Known limits and ideas](#11-known-limits-and-ideas)
12. [License](#12-license)
13. [Author](#13-author)

---

## 1. Why Franzy

A bank statement is a long list of merchants and amounts. Working out how much went on travel or shopping means going through it by hand, and doing it again next month. Franzy does the sorting and adding for you, and keeps your category rules for the next statement.

---

## 2. Screenshots

| Upload a statement | Payments received |
|---|---|
| ![Franzy finance dashboard home page with CSV bank statement upload](assets/homepage.png) | ![Franzy payments summary showing total credits and a table of payments received](assets/credits.png) |

**Expenses, category totals and chart**

![Franzy expense tracker showing categorised transactions, totals by category and a pie chart of spending](assets/dashboard.png)

---

## 3. Features

**Statement upload**
- Reads CSV files and cleans column names, dates and amounts with thousands separators
- Shows an error message if a file can't be read

**Categories**
- Matches each transaction's merchant name to your saved rules
- Puts anything it doesn't recognise under "Uncategorized"
- Lets you add categories and change any transaction's category in the table

**Expenses**
- Editable table of every expense
- Total for each category, largest first
- Interactive pie chart of spending by category

**Payments**
- Total money received, with a table of every payment

---

## 4. How it works

```mermaid
flowchart TD
    CSV["Bank statement<br/>CSV file"] --> CLEAN["Clean the data<br/>columns, dates, amounts"]
    RULES["categories.json<br/>saved category rules"] --> SORT["Match merchants<br/>to categories"]
    CLEAN --> SORT
    SORT --> DEBIT["Expenses tab<br/>table, totals, pie chart"]
    SORT --> CREDIT["Payments tab<br/>total and table"]
    DEBIT -->|"Apply Changes"| RULES
```

---

## 5. Technology stack

| Layer | Technology |
|---|---|
| Language | [Python](https://www.python.org/) |
| Web interface | [Streamlit](https://streamlit.io/) |
| Data handling | [Pandas](https://pandas.pydata.org/) |
| Charts | [Plotly Express](https://plotly.com/python/plotly-express/) |
| Storage | A local JSON file, `categories.json` |

Last checked with Python 3.14, Streamlit 1.68, Pandas 3.1 and Plotly 7.2.

---

## 6. Getting started

You need [Python 3.11 or newer](https://www.python.org/downloads/) and [Git](https://git-scm.com/downloads).

**1. Get the code**

```bash
git clone https://github.com/mabdullahkhurshid/franzy.git
cd franzy
```

**2. Create a virtual environment**

Windows (PowerShell):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

macOS and Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**3. Install the packages and start the app**

```bash
pip install streamlit pandas plotly
streamlit run main.py
```

Franzy opens in your browser at [http://localhost:8501](http://localhost:8501).

---

## 7. Using the app

1. **Upload a statement.** Try the included `bank_statement.csv`, which has 50 sample transactions.
2. **Check your expenses.** Each one already has a category if its merchant is in your rules.
3. **Add a category.** Type a name, such as "Groceries", and press **Add Category**.
4. **Change a transaction.** Click its category in the table, choose another one and press **Apply Changes**. Franzy saves the merchant as a rule.
5. **See the totals.** Scroll down for the summary and pie chart.
6. **Check money received** in the **Payments (Credits)** tab.

---

## 8. CSV format

The file needs these columns:

| Column | Example | Notes |
|---|---|---|
| `Date` | `15 Feb 2025` | Day, short month name, year |
| `Details` | `Daraz` | Merchant name, used to choose the category |
| `Amount` | `8520.94` | Thousands separators such as `8,520.94` also work if the value is in quotes |
| `Debit/Credit` | `Debit` | `Debit` for an expense, `Credit` for a payment |

The sample file also has `Currency` and `Status`. They are shown in the Payments tab but not used in any calculation.

---

## 9. Category rules

Rules are kept in `categories.json`, with the merchant names under each category. You can edit the file by hand:

```json
{
  "Uncategorized": [],
  "Shopping": ["Daraz", "Imtiaz Supermarket", "Al-Fatah"],
  "Travel": ["PIA", "PC Hotel Karachi", "Careem"],
  "Subscriptions": ["Netflix Pakistan"]
}
```

A merchant has to match the whole `Details` text. Capital letters don't matter, so `daraz` matches "Daraz", but "Daraz Order 123" does not.

---

## 10. Project structure

```text
franzy/
├─ main.py               the Streamlit app
├─ categories.json       saved category rules
├─ bank_statement.csv    sample statement with 50 transactions
├─ assets/               demo GIF, screenshots and social preview
└─ documentaion/         project report (PDF)
```

The full project report, with requirements, UML diagrams and the test plan, is in [Franzy Documentation.pdf](documentaion/Franzy%20Documentation.pdf).

---

## 11. Known limits and ideas

**Known limits**
- Amounts are always shown in Pakistani rupees (PKR)
- Reversed payments are still counted in Total Payments
- If a merchant is listed under two categories, the one lower in `categories.json` is used. Remove the old entry after moving a merchant
- Categories can be added in the app, but only removed by editing `categories.json`

**Ideas for later**
- Match part of a merchant name
- Monthly trends and a date filter
- More currencies and date formats
- Download of the categorised statement

---

## 12. License

MIT License. Copyright © 2025 Muhammad Abdullah.

---

## 13. Author

**Muhammad Abdullah**, Lahore Garrison University, Lahore

- GitHub: [@mabdullahkhurshid](https://github.com/mabdullahkhurshid)
- LinkedIn: [mabdullahkhurshid](https://www.linkedin.com/in/mabdullahkhurshid/)

Found a bug or have an idea? [Open an issue](https://github.com/mabdullahkhurshid/franzy/issues). If Franzy is useful to you, a star helps others find it.
