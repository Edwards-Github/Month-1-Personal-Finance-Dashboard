# Project Modules

## 📊 Expense Tracker (`expense_tracker.py`)

A two-class module for logging, organizing, and analyzing personal expenses.

### `Expense`
Represents a single expense entry with four attributes: `amount`, `category`, `description`, and `date`.

### `ExpenseTracker`
Manages a collection of `Expense` objects. Accepts an optional list of existing expenses on initialization.

| Method | Description |
|---|---|
| `add(expense)` | Adds an `Expense` object to the tracker |
| `display_expenses()` | Prints all expenses with their date, category, description, and amount |
| `group_by_category(category)` | Returns a list of all expenses matching the given category |
| `filter_dates(start, end)` | Returns expenses within a date range, sorted chronologically |
| `monthly_totals()` | Returns a dict mapping `(year, month)` tuples to total spending for that month |
| `monthly_summary()` | Prints all expenses grouped by month |
| `total()` | Returns the sum of all expense amounts |
| `export_to_csv()` | Exports all expenses to `ExpenseTracker.txt` in CSV format |
| `expense_generator()` | Returns a generator that yields each expense one at a time |

---

## 📇 Contact Manager (`contact_manager.py`)

A set of functions for managing a contacts dictionary where each key is a name and each value is a list of `[phone, email]`.

| Function | Description |
|---|---|
| `add_contact(contacts, name, info)` | Adds a new contact by extending the contacts dict with the given name and info list |
| `find(contacts, name)` | Returns the contact info for a given name, or `"No contact info found."` if the name doesn't exist |
| `edit(contacts, name, info)` | Updates the info for an existing contact; prints a message if the contact is not found |
| `list_contacts(contacts)` | Prints a numbered list of all contact names |

---

## ⏱️ Utils (`utils.py`)

A utility module containing reusable decorator functions.

### `execution_timer(base_fn)`
A decorator that wraps any function and prints how long it took to execute, in seconds. Useful for measuring the runtime of time-dependent tasks.

```python
@execution_timer
def my_function():
    ...
# Output: Task time: 1.002s
```

---

## 🍵 Tea (`tea.py`)

A demonstration script that uses the `execution_timer` decorator from `utils.py` to time tea brewing functions.

| Function | Description |
|---|---|
| `brew_tea(tea_type, steep_time)` | Simulates brewing a given tea type for `steep_time` seconds, then prints when it's ready |
| `make_matcha()` | Simulates making matcha with a fixed 1-second steep time |

Both functions are decorated with `@execution_timer`, so each call prints the total time taken after the tea is ready.
