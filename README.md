# 📚 Small Projects – College Industrial Skill Program

This repository contains a collection of **small, practical Python projects** developed during a **College Industrial Skill Development Program**, focusing on real-world problems and clean, beginner-friendly implementations.

***

## 📂 Project List

| Code | File Name                       | Project Name                                      |
|------|---------------------------------|---------------------------------------------------|
| 01   | `Data_genration_and_creation_code.py` | Skill Match & Profile Formatter                   |
| 02   | `Expense_tracker.py`           | CLI Expense Tracker (CSV-based)                   |
| 03   | `web_scrapping_news.py`        | Indian News Verification System (Web Scraping)    |

***

## 🔢 Code 01 – Skill Match & Profile Formatter  
**File:** `Data_genration_and_creation_code.py`

- Stores a candidate profile in a Python dictionary (name, job role, skills, experience, status).  
- Prints the profile in a clean, readable style, expanding lists (like skills) into numbered items.  
- Compares the candidate’s skills against a required skill set and calculates a **matching percentage**.  
- Helps demonstrate basic **data structures and simple matching logic** for resume/skill screening.  
- Concepts used: dictionaries, lists, loops, string formatting, basic comparison logic.

***

## 💰 Code 02 – CLI Expense Tracker (CSV-based)  
**File:** `Expense_tracker.py`

- A command-line **personal expense tracker** that persists data in a local `expenses.csv` file.  
- Features:
  - Add new expenses (date, category, description, amount, payment method).  
  - View all expenses in a formatted table with IDs.  
  - Update an expense by ID (press ENTER to keep existing values).  
  - Delete an expense by ID.  
- Automatically creates the CSV file if it does not exist and validates user input (dates, amounts, IDs).  
- Concepts used: file handling (`csv`, `os`), input validation, loops, functions, basic CRUD operations.

***

## 📰 Code 03 – Indian News Verification System  
**File:** `web_scrapping_news.py`

- A **headline verification tool** that checks an Indian news headline across **15 major news channels**.  
- Uses multiple strategies:
  - SerpAPI integration (or simulated API results in demo mode).  
  - Direct website search with HTTP requests and HTML parsing via BeautifulSoup.  
- Aggregates matching article links per channel and computes a **verification score** based on how many channels report the story.  
- Prints a detailed console report:
  - Total articles found and channels covering the news.  
  - Grouped links per channel.  
  - Final status: *Highly Verified*, *Moderately Verified*, *Limited Verification*, or *Unverified*.  
- Concepts used: HTTP requests, sessions, user-agent rotation, basic web scraping, simple rate limiting, and report-style console formatting.

***

## 🛠 Tech Stack

- **Language:** Python 3  
- **Standard library:** `csv`, `os`, `datetime`, `time`, `random`, `urllib.parse`  
- **Third-party:**  
  - `requests`  
  - `beautifulsoup4` (for `web_scrapping_news.py`)

***

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>.git
   cd small-projects
   ```

2. **(Optional) Create a virtual environment and install dependencies:**
   ```bash
   pip install requests beautifulsoup4
   ```

3. **Run a specific project:**
   ```bash
   # Code 1 – Skill Match & Profile Formatter
   python Data_genration_and_creation_code.py

   # Code 2 – CLI Expense Tracker
   python Expense_tracker.py

   # Code 3 – Indian News Verification System
   python web_scrapping_news.py
   ```
