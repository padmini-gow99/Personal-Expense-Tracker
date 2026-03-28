# 💰 Personal Expense Tracker

A simple and efficient **command-line based expense tracker** built using Python.
This project helps you record, view, and analyze your daily expenses with ease.

---
🚀 Features

* ➕ Add new expenses
* 📋 View all expenses in a clean table format
* 💰 Calculate total spending
* 📊 View category-wise expense summary
* 💾 Save data persistently using JSON

---

## 🏗️ Project Structure

```
expense-tracker/
├─ src/
│  ├─ main.py        # Entry point (CLI menu)
│  ├─ tracker.py     # Business logic
│  └─ storage.py     # File handling (JSON)
├─ data/
│  └─ expenses.json  # Stored expense data
├─ README.md
└─ .gitignore
```

---

## 🧰 Tech Stack

* Python 🐍
* JSON (for data storage)
* Tabulate (for table display)

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```
git clone <your-repo-url>
cd expense-tracker
```

### 2. Create virtual environment

```
python -m venv .venv
```

### 3. Activate virtual environment

**Windows:**

```
.venv\Scripts\activate
```

**Mac/Linux:**

```
source .venv/bin/activate
```

### 4. Install dependencies

```
python -m pip install tabulate
```

---

## ▶️ Run the Application

```
python src/main.py
```

---

## 🧪 Example Usage

```
1) Add Expense
2) View All Expenses
3) Total Spending
4) Category Summary
5) Save & Exit
```

---

## 📌 Sample Data Format

```json
{
  "date": "2026-03-02",
  "amount": 120.0,
  "category": "Travel",
  "description": "Uber Auto"
}
```

---

## 🎯 Future Improvements

* ✏️ Edit/Delete expenses
* 🔍 Filter by date or category
* 📅 Monthly reports
* 📤 Export to CSV
* 🌐 Convert to web app using FastAPI

---

## 👩‍💻 Author

**Padmini Bolem**

---

⭐ Acknowledgements

This project was built as part of learning Python and backend fundamentals.

---

## 📄 License

This project is open-source and available under the MIT License.
