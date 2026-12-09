# PowerKey for PowerSchool

**Automated quiz grader, flashcard short-answer reviewer, and multi-class Student ID matcher built specifically for PowerSchool (PowerTeacher Pro) — 100% browser-based with zero server uploads.**

> 📋 **Quick Docs:** [Testing Checklist](/tests/TESTING_CHECKLIST.md) • [FAQ](/docs/FAQ.md) • [Docs](https://airpioa.github.io/PowerKey/docs)

🔗 **Repository:** [https://github.com/airpioa/PowerKey/](https://github.com/airpioa/PowerKey/)  
📝 **PowerSchool-Ready Google Forms Template:** [PowerKey Form Template (`Last, First` & `Period`)](https://docs.google.com/forms/d/1BeYfDml1y_ktH1d9IDcJJ2mR89DE_KEYqdzI03FY4rk/template/preview)

---

## 🎯 Built for PowerSchool Teachers

PowerKey bridges the gap between Google Forms / spreadsheet quizzes and **PowerSchool (PowerTeacher Pro)**. Because students often enter nicknames, `Last, First` formatting, or omit their Student ID on quizzes, PowerKey automatically matches student submissions against your PowerSchool class rosters, grades all question types, and outputs clean `Student ID` + `Score` CSV files ready for **PowerTeacher Pro → Import Scores**.

---

## ✨ Key Features

- **Direct PowerSchool (PowerTeacher Pro) CSV Export:** Exports class-by-class CSV files formatted specifically for PowerTeacher Pro's score importer, supporting:
  - Raw Points Earned
  - Percentage (`0–100`)
  - **1–4 Standards-Based Grading** (`4, 3, 2, 1`)
  - **Letter Grades** (`A, B, C, D, F`)
- **Unmatched Student ID Alarm:** Alerts you immediately with a banner and audio cue if any quiz response cannot be matched to a PowerSchool Student ID, letting you assign or hand-type missing IDs before exporting.
- **Zero-Server Privacy (FERPA Friendly):** Runs 100% locally in your web browser. Student names, PowerSchool IDs, emails, and grades never leave your device.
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
- **Offline Caching & `.pwrkey` Backups:** Automatically caches in your browser for offline classroom use, checks for updates with config carry-over, and exports checksum-protected `.pwrkey` backup files.

---

## 🚀 PowerSchool Workflow (4 Steps)

1. **Create Your Quiz:** Copy the [PowerKey Google Forms Template](https://docs.google.com/forms/d/1BeYfDml1y_ktH1d9IDcJJ2mR89DE_KEYqdzI03FY4rk/template/preview) (pre-configured for `Last, First` name and `Period`).
2. **Submit the Answer Key:** Fill out the form once with `ANSWER` as the Name, then export responses as `.xlsx` or `.csv`.
3. **Match PowerSchool Rosters & Grade:** Upload your quiz responses and PowerSchool class roster(s) under **Setup & Grade**, review any short-answer flashcards, and resolve any unmatched Student IDs.
4. **Import into PowerTeacher Pro:**
   - Click **Export PowerSchool CSV** on the **Results** tab.
   - Open your assignment's scoresheet in **PowerTeacher Pro**, click the **Settings (Gear Icon) → Import Scores**, and map `Student ID` and `Score`.

---

## 📄 License
Licensed under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** — free to use and modify in any personal or educational project, non-commercial use only, with attribution linking back to this repository.
