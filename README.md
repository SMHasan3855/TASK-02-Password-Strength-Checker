# 🔒 Password Strength Checker

A simple GUI tool that evaluates password strength and gives improvement suggestions — built with Python for Cybersecurity Internship Task 2.

---

## 📸 Features

- ✅ Real-time strength checking as you type
- ✅ Uses *Regular Expressions* to validate character types
- ✅ Strength ratings: Weak / Moderate / Strong / Very Strong
- ✅ Visual strength bar (4 segments)
- ✅ Checklist showing which criteria are met
- ✅ Improvement suggestions
- ✅ Show / Hide password toggle

---

## 🛠️ Requirements

- Python 3.x
- No extra libraries needed — uses built-in tkinter and re

---

## ▶️ How to Run

bash
python password_strength_checker.py


---

## 🧠 How It Works

The program uses Python's re (regular expressions) module to check:

| Check | Regex Used |
|---|---|
| Uppercase letters | [A-Z] |
| Lowercase letters | [a-z] |
| Numbers | \d |
| Special symbols | [!@#$%^&*...] |
| Length ≥ 8 | len(pwd) >= 8 |
| Length ≥ 12 | len(pwd) >= 12 |

Each check adds to a score → score maps to a rating → suggestions shown for missing checks.

---

## 📁 File Structure


password-strength-checker/
│
├── password_strength_checker.py   # Main application
└── README.md                      # This file


---

Cybersecurity Internship — Task 2  
Built with Python & Tkinter
