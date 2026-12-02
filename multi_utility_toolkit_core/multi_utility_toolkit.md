# 🧰 Multi-Utility Toolkit

### A Python menu-driven toolkit built with standard modules, custom modules and packages

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![Type](https://img.shields.io/badge/Interface-Console%20Menu-success)
![Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-blue)

[🎬 Watch Demo](#-demo-video) · [📸 Screenshots](#-output-screenshots) · [🚀 Get Started](#-installation--usage) · [📁 Structure](#-project-structure)

---

## 📑 Table of Contents

- [📖 About the Project](#-about-the-project)
- [✨ Features](#-features)
- [🎬 Demo Video](#-demo-video)
- [📸 Output Screenshots](#-output-screenshots)
- [📁 Project Structure](#-project-structure)
- [🚀 Installation & Usage](#-installation--usage)
- [🧩 Modules Overview](#-modules-overview)
- [💻 Sample Console Output](#-sample-console-output)
- [🧠 Concepts Demonstrated](#-concepts-demonstrated)
- [📝 Assumptions](#-assumptions)
- [🛠️ Troubleshooting](#️-troubleshooting)
- [👤 Author](#-author)

---

## 📖 About the Project

The **Multi-Utility Toolkit** is a Python application that brings many everyday utilities together in one
menu-driven program. It shows how Python's **modular structure** works by combining:

- 📦 **Built-in modules** – `datetime`, `time`, `math`, `random`, `uuid`
- 🛠️ **Custom modules** – file operations, unit conversions, logging
- 🗂️ **A package** – the `toolkit/` folder, initialised with `__init__.py`
- 🔍 **Dynamic exploration** – inspect any module with `dir()`

> 💡 **Example use case:** a small business owner calculates working hours, generates random passwords for the
> team, assigns unique IDs to invoices, saves logs to text files and explores the toolkit's capabilities.

---

## ✨ Features

| # | Menu Option | What it does |
|---|-------------|--------------|
| 1️⃣ | 🕒 **Datetime & Time** | Current date/time, date difference, custom formats (`strftime`), stopwatch, countdown timer, working-hours calculator |
| 2️⃣ | 🧮 **Mathematical Operations** | Factorial, compound interest, trigonometry & logarithms, area of shapes, unit conversions |
| 3️⃣ | 🎲 **Random Data Generation** | Random number, random list + sampling, secure password, OTP, dice-game simulation |
| 4️⃣ | 🆔 **Unique Identifiers (UUID)** | UUID4 and short invoice IDs |
| 5️⃣ | 📄 **File Operations** | Create, write, read and append text files (custom module) |
| 6️⃣ | 🔍 **Explore Module Attributes** | List all attributes of any module using `dir()` |
| 7️⃣ | 🚪 **Exit** | Close the program |

Extra highlights:

- 📝 Every action is **logged with a timestamp** to `logs/toolkit_log.txt`
- 🛡️ **Input validation** – wrong choices, dates or files never crash the program
- 🔐 Passwords and OTPs use secure OS-level randomness and are **never written to the log**

---

## 🎬 Demo Video


https://github.com/user-attachments/assets/c61bcb9d-cd90-42d5-a3ba-fb293e7766c4



---

## 📸 Output Screenshots
<img width="566" height="640" alt="Screenshot 2026-12-02 191909" src="https://github.com/user-attachments/assets/af6a06cc-e379-4a59-a08a-736013addaaa" />
<img width="556" height="590" alt="Screenshot 2026-12-02 193515" src="https://github.com/user-attachments/assets/875bdedb-b8b8-499a-a5e2-c216291965d6" />
<img width="455" height="575" alt="Screenshot 2026-12-02 193616" src="https://github.com/user-attachments/assets/bb502734-2d66-4998-b506-b51ba440113c" />
<img width="521" height="426" alt="Screenshot 2026-12-02 193712" src="https://github.com/user-attachments/assets/1fdb219d-cdbd-45b6-a577-76b1c0dc424f" />
<img width="457" height="552" alt="Screenshot 2026-12-02 193824" src="https://github.com/user-attachments/assets/96031bd8-13ff-4331-be93-15fc93427f25" />
<img width="1433" height="482" alt="Screenshot 2026-12-02 193944" src="https://github.com/user-attachments/assets/ca45b925-8aa6-4ec4-b92b-6f1cedcc9a61" />
<img width="710" height="353" alt="Screenshot 2026-12-02 193958" src="https://github.com/user-attachments/assets/e5e7b6a8-5cbb-4435-a091-f56eef6964a2" />




---

## 📁 Project Structure

```
multi_utility_toolkit/
├── 📄 main.py                 # Menu-driven user interface
├── 📄 README.md               # Project documentation
├── 📄 USER_GUIDE.md           # Step-by-step usage guide
├── 🗂️ images/                 # Screenshots used in this README
├── 📦 toolkit/                # The package
│   ├── __init__.py            # Initialises the package
│   ├── datetime_utils.py      # datetime + time operations
│   ├── math_utils.py          # math, trigonometry, geometry
│   ├── random_utils.py        # random data, passwords, OTPs, games
│   ├── uuid_utils.py          # unique identifiers
│   ├── file_ops.py            # custom module – file handling
│   ├── unit_tools.py          # custom module – unit conversions
│   ├── explorer.py            # dir()-based module explorer
│   └── logger_utils.py        # custom module – saves logs
├── 📝 logs/                   # Auto-created: toolkit_log.txt
└── 📂 output/                 # Auto-created: files made from the menu
```

---

## 🚀 Installation & Usage

### ✅ Requirements
- 🐍 Python **3.8 or newer**
- No third-party packages needed

### 📥 Steps

```bash
# 1. Download or clone the project
git clone https://github.com/YOUR_USERNAME/multi_utility_toolkit.git

# 2. Move into the project folder
cd multi_utility_toolkit

# 3. Run the toolkit
python main.py
```

Type the number of an option, press **Enter**, and follow the prompts. Choose **7** in the main menu to exit.

> 🧪 Every module also has a demo block, so you can test it on its own, e.g.
> `python -m toolkit.math_utils`

---

## 🧩 Modules Overview

| 📦 Module | 🔧 Type | 📚 Uses | 📋 Purpose |
|-----------|---------|---------|-----------|
| `datetime_utils` | Standard-module wrapper | `datetime`, `time` | Dates, stopwatch, countdown, working hours |
| `math_utils` | Standard-module wrapper | `math` | Factorial, interest, trigonometry, area |
| `random_utils` | Standard-module wrapper | `random`, `string` | Numbers, lists, passwords, OTPs, dice game |
| `uuid_utils` | Standard-module wrapper | `uuid` | UUID4 and invoice IDs |
| `file_ops` | ⭐ Custom | `os` | Create / write / read / append files |
| `unit_tools` | ⭐ Custom | – | Length, weight and temperature conversion |
| `logger_utils` | ⭐ Custom | `datetime`, `os` | Saves logs to text files |
| `explorer` | Utility | `importlib`, `dir()` | Explore module attributes dynamically |

---

## 💻 Sample Console Output

#### 🏠 Main menu

```text
==========================
Welcome to Multi-Utility Toolkit
==========================
Choose an option:
1. Datetime and Time Operations
2. Mathematical Operations
3. Random Data Generation
4. Generate Unique Identifiers (UUID)
5. File Operations (Custom Module)
6. Explore Module Attributes (dir())
7. Exit
==========================
Enter your choice: 1
```

#### 🕒 Date difference

```text
Enter the first date (YYYY-MM-DD): 2024-12-25
Enter the second date (YYYY-MM-DD): 2025-01-04
Difference: 10 days
==========================
```

#### 🧮 Compound interest

```text
Enter principal amount: 1000
Enter rate of interest (in %): 5
Enter time (in years): 2
Total Amount: 1102.50
Compound Interest: 102.50
==========================
```

#### 🎲 Random password

```text
Enter password length: 8
Generated Password: Kd8@qzP!
==========================
```

#### 📄 File operations

```text
Enter file name: example.txt
File created successfully!
==========================
Enter file name: example.txt
Enter data to write: This is a sample file.
Data written successfully!
==========================
Enter file name: example.txt
File Content:
This is a sample file.
==========================
```

#### 🚪 Exit

```text
==========================
Thank you for using the Multi-Utility Toolkit!
==========================
```

---

## 🧠 Concepts Demonstrated

- ✅ Importing **built-in** and **custom** modules
- ✅ Organising code into a **package** with `__init__.py`
- ✅ The `__name__ == "__main__"` paradigm for reusable code
- ✅ Dynamic exploration with **`dir()`** and `importlib`
- ✅ **File handling** (`open`, `with`, read / write / append modes)
- ✅ **Exception handling** with `try` / `except`
- ✅ **Menu-driven** programs using functions, lists and dictionaries
- ✅ Logging and documentation best practices

---

## 📝 Assumptions

1. 💰 The compound-interest option shows both the **total amount** and the **interest earned**.
2. ➕ Three sub-menus contain one extra item so every requirement is reachable:
   *Calculate Working Hours*, *Unit Conversions* and *Dice Game Simulation*. "Back to Main Menu" is always last.
3. 📐 Trigonometric functions use **degrees**; logarithms are available from the same option.
4. 📅 Date difference is always positive, whichever date is entered first.
5. 📂 Files are stored inside the `output/` folder only, for safety.
6. 🕰️ Working hours use 24-hour `HH:MM`; an earlier end time means the shift passes midnight.
7. 🔑 UUIDs use version 4 (random).

---

## 🛠️ Troubleshooting

| ⚠️ Problem | ✅ Solution |
|-----------|------------|
| `python` is not recognised | Install Python and tick **“Add Python to PATH”**, or try `py main.py` |
| `ModuleNotFoundError: toolkit` | Run the command from **inside** the `multi_utility_toolkit` folder |
| `Invalid date` message | Use the format `YYYY-MM-DD`, e.g. `2025-01-04` |
| `File does not exist` | Create it first with **File Operations → Create a new file** |

---


---

⭐ **If you found this project helpful, give it a star!** ⭐

*Shaping “skills” for “scaling” higher…!!!*
