# PowerKey

**100% browser-based automated quiz grader, flashcard short-answer reviewer, and multi-class Student ID matcher with direct PowerSchool (PowerTeacher Pro) CSV export.**

🔗 **Repository:** [https://github.com/airpioa/PowerKey/](https://github.com/airpioa/PowerKey/)  
📝 **Starter Google Forms Template:** [PowerKey Form Template (`Last, First` & `Period`)](https://docs.google.com/forms/d/1BeYfDml1y_ktH1d9IDcJJ2mR89DE_KEYqdzI03FY4rk/template/preview)

---

## ✨ Key Features

- **Zero-Server Privacy (FERPA Friendly):** Runs 100% locally in your web browser. Student names, IDs, emails, and grades never leave your device.
- **Automatic `ANSWER` Key Detection & Spoof Protection:** Submit one form response with `ANSWER` in the Name column to serve as the grading key. If a student tries to submit a fake `ANSWER` row, PowerKey flags the attempt and prompts you to verify the real key.
- **11 Flexible Grading Modes & Custom Weights:**
  - Auto (Ignore Case) & Exact Match (Case-Sensitive)
  - Multi-Select (Partial Credit with wrong-choice penalty & All-or-Nothing)
  - Contains Any Keyword & Contains All Keywords
  - Numeric (`±` Tolerance)
  - Regex Pattern (Ignore Case & Case-Sensitive)
  - Manual Flashcard Review & Completion Credit
  - Custom base points and weight multipliers (`x`) per question
- **Flashcard Short-Answer Grader:** Swipe through open-ended responses one card at a time on mobile/touchscreens or use keyboard shortcuts (`1` = 0 pts, `2` = Half Credit, `3` = Full Credit).
- **Multi-Class Roster Matching & Hand-Typed IDs:** Upload single or multi-tab Excel/CSV rosters to fuzzy-match student names (`Last, First`, nicknames, or emails) to official Student IDs, or hand-type missing IDs directly into your saved roster.
- **PowerSchool (PowerTeacher Pro) Ready:** Supports Raw Points, Percentage, **1–4 Standards-Based Grading**, and **Letter Grades (A–F)**, plus an **Unmatched ID Alarm** before export.
- **Offline Caching & `.pwrkey` Backups:** Automatically caches in your browser for offline classroom use, checks for updates with config carry-over, and exports checksum-protected `.pwrkey` backup files.

---

## 🚀 Quick Start Workflow

1. **Create Your Quiz:** Copy the [PowerKey Google Forms Template](https://docs.google.com/forms/d/1BeYfDml1y_ktH1d9IDcJJ2mR89DE_KEYqdzI03FY4rk/template/preview) (or use any spreadsheet with a Name column).
2. **Submit the Answer Key:** Fill out the form once with `ANSWER` as the Name, then export responses as `.xlsx` or `.csv`.
3. **Load Rosters & Grade:** Open PowerKey, upload your quiz responses and class roster(s) under **Setup & Grade**, review any short-answer flashcards, and resolve any unmatched student IDs.
4. **Import into PowerSchool:**
   - Click **Export PowerSchool CSV** on the **Results** tab.
   - In **PowerTeacher Pro**, open your assignment's scoresheet, click the **Settings (Gear Icon) → Import Scores**, and map `Student ID` and `Score`.

---

## 🛠️ Repository Files

- `index.html` — Complete self-contained single-file web application (HTML, CSS, JS, Service Worker offline cache).
- `test_quiz_responses.csv` & `test_multiclass_roster.csv` — Sample test files covering all 11 grading modes, spoof detection, and multi-period ID matching.
- `TESTING_CHECKLIST.md` — Step-by-step verification guide.
- `.github/ISSUE_TEMPLATE/` — Structured bug report (with PII-free `.pwrkey` diagnostics) and feature request templates.

---

## 📄 License

Powered by **PowerKey** ([https://github.com/airpioa/PowerKey/](https://github.com/airpioa/PowerKey/))  
Licensed under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** — free to use and modify in any personal or educational project, non-commercial use only, with attribution linking back to this repository.
