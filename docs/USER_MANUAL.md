# PowerKey User Manual

Complete reference manual for **PowerKey** (<https://github.com/airpioa/PowerKey/>) — a 100% browser-based automated quiz grader, flashcard short-answer reviewer, and multi-class Student ID matcher built for **PowerSchool (PowerTeacher Pro)**.

---

## Table of Contents

1. [Overview & Privacy Architecture](#overview--privacy-architecture)
2. [Preparing Quizzes & Rosters](#preparing-quizzes--rosters)
3. [Answer Key Detection & Spoof Protection](#answer-key-detection--spoof-protection)
4. [All 11 Grading Modes & Weights](#all-11-grading-modes--weights)
5. [Flashcard Short-Answer Grader](#flashcard-short-answer-grader)
6. [Student ID Matching & Unmatched Alarms](#student-id-matching--unmatched-alarms)
7. [PowerSchool (PowerTeacher Pro) Export & Import](#powerschool-powerteacher-pro-export--import)
8. [Settings & Multi-Class Roster Directory](#settings--multi-class-roster-directory)
9. [Portable `.pwrkey` Backups, Offline Caching & Auto-Updates](#portable-pwrkey-backups-offline-caching--auto-updates)
10. [Mobile, Touch & Accessibility Controls](#mobile-touch--accessibility-controls)
11. [Reporting Bugs Safely (PII-Free Diagnostics)](#reporting-bugs-safely-pii-free-diagnostics)

---

## Overview & Privacy Architecture

PowerKey runs **100% locally inside your web browser** using client-side JavaScript.

* **Zero Server Uploads:** Student names, PowerSchool Student IDs, emails, quiz answers, and grades never leave your device.
* **Persistent Local Storage:** Saved rosters, question weights, and preferences are stored in your browser's `localStorage` and Cache API so they remain available across sessions and offline.
* **Navigation Views:**
  * **Overview:** Quick workflow summary, starter templates, and PowerTeacher Pro import steps.
  * **Guide:** Visual 4-step walkthrough and PowerSchool mapping guide.
  * **Setup & Grade:** Upload quiz responses and rosters, map columns, configure grading modes/weights, and run the auto-grader.
  * **Settings:** Adjust name-matching sensitivity, PowerSchool score formatting, 1–4 / letter thresholds, offline caching, and the multi-class roster editor.
  * **Results:** View summary analytics, resolve unmatched Student IDs, launch the Flashcard Grader, and export PowerSchool or full gradebook files.

---

## Preparing Quizzes & Rosters

### Quiz Response Spreadsheets (`.xlsx`, `.xls`, `.csv`)
* Start from the **[PowerKey Google Forms Template](https://docs.google.com/forms/d/1BeYfDml1y_ktH1d9IDcJJ2mR89DE_KEYqdzI03FY4rk/template/preview)** or use any existing quiz spreadsheet.
* **Required Columns:**
  * A **Student Name** column (supports `"First Last"` or `"Last, First"`).
  * One or more question columns.
* **Optional Columns:**
  * **Period / Class:** Helpful if two periods have students with identical names. If omitted, PowerKey infers the class from your saved rosters.
  * **Email Address:** Used as an exact primary identifier when matching against roster emails.
  * **Timestamp:** Used to identify the earliest submission when verifying duplicate `ANSWER` keys.
* **Starter Templates:** Click **Starter Spreadsheets** on the Overview page (or **Starter Files** in Setup & Grade) to download pre-formatted quiz and roster files.

### Class Roster Spreadsheets (`.xlsx`, `.xls`, `.csv`)
PowerKey automatically detects standard PowerSchool roster headers:
* **Student ID:** Detected via `ID`, `Number`, `OSIS`, `Lunch`, or `Code`.
* **Student Name:** Detected via `Student Name`, `Name`, `Full Name`, or separate `First Name` + `Last Name` columns.
* **Email (Optional):** Detected via `Email` or `E-Mail`.
* **Class / Period (Optional):** Detected via `Class`, `Period`, `Section`, or `Course`. If you upload a multi-tab Excel workbook, each worksheet tab name is automatically treated as a class period.

---

## Answer Key Detection & Spoof Protection

1. **Automatic Key Detection:** When you upload quiz responses, PowerKey scans the Student Name column for a row matching `ANSWER`, `ANSWER KEY`, or `KEY` (case-insensitive).
2. **Manual Key Selection:** If you forgot to name the row `ANSWER`, select any row manually using **Step 3 → Answer Key Row**.
3. **Anti-Spoofing Protection:** If a student submits a response with `ANSWER` as their name to try to override the key:
   * PowerKey triggers the **Multiple or Suspicious ANSWER Keys Detected** modal, displaying timestamps, emails, and answer previews so you can select your authentic key.
   * Any non-selected `ANSWER` rows are excluded from acting as the key, graded as regular student rows, flagged with `⚠️ FAKE KEY ATTEMPT` in the gradebook, and summarized in a **SECURITY REPORT** banner on the **Results** tab.

---

## All 11 Grading Modes & Weights

In **Setup & Grade → Step 3**, each question column can be toggled on/off and configured with its own **Grading Type**, **Base Pts**, and **Weight (`x`)** multiplier (`Effective Points = Base Pts × Weight`).

| Grading Type | How It Scores Responses | Best Used For |
| :--- | :--- | :--- |
| **Auto (Ignore Case)** | Ignores uppercase/lowercase differences and extra whitespace. | Standard multiple choice, fill-in-the-blank, vocabulary. |
| **Exact Match (Case-Sensitive)** | Requires character-for-character and capitalization match. | Case-sensitive codes, chemical symbols, syntax. |
| **Regex Pattern (Ignore Case)** | Tests the student response against a regular expression (supports `/pattern/flags` or raw patterns), ignoring case. | Accepting multiple valid phrasing variants (e.g., `/^(H2O\|water)$/i`). |
| **Regex Pattern (Case-Sensitive)** | Tests the student response against a case-sensitive regular expression. | Formatted IDs or strict patterns (e.g., `/^BIO-\d{3}$/`). |
| **Manual (Flashcard Review)** | Marks the question for interactive card-by-card teacher grading in the Flashcard Grader. | Open-ended short answers, explanations, essays. |
| **Multi-Select (Partial Credit)** | Splits comma/semicolon-separated selections; awards fractional credit for right choices minus a penalty for wrong choices (`min 0`). | Checkboxes / "Select all that apply" questions. |
| **Multi-Select (All-or-Nothing)** | Requires the exact set of selections (order-independent) for full credit; `0` otherwise. | Strict multi-select questions. |
| **Contains Any Keyword** | Awards full credit if the response includes at least one comma/semicolon/pipe-separated keyword from the key. | Short responses where any one of several concepts is valid. |
| **Contains All Keywords** | Awards full credit only if the response contains every keyword listed in the key. | Multi-part short answers requiring specific terms. |
| **Numeric (± Tolerance)** | Parses numeric values and awards full credit if `|Student - Key| <= Tolerance`. | Math, measurements, lab calculations with rounding tolerance. |
| **Completion Credit** | Awards full credit for any non-blank response. | Exit tickets, reflections, survey check-ins. |

* **Bulk Actions:** Use **Select All / Deselect All** or **Set all active to → Apply** at the top of Step 3 to update all selected questions at once.
* **Automatic Memory:** Column configurations are saved in `localStorage` by question header so future quizzes with the same column names auto-populate your preferred settings.

---

## Flashcard Short-Answer Grader

When one or more questions use **Manual (Flashcard Review)**:
1. Clicking **Grade Responses & Open Review** automatically opens the **Flashcard Grader** modal (can be toggled in **Settings**).
2. Each card shows the **Student Name**, **Question Prompt**, **Student Response**, and **Reference Answer Key**.
3. **Fast Grading Controls:**
   * **Keyboard Shortcuts:** `1` = 0 pts (Incorrect), `2` = Half Credit, `3` = Full Credit, `←` / `→` = Previous / Skip card.
   * **Touch Swipe Gestures:** Swipe **Right** for Full Credit, swipe **Left** for `0 pts`.
   * **Custom Points:** Enter any custom point value and click **Save & Next**.
   * **Ungraded Only Toggle:** Filter to only unreviewed cards or uncheck to revisit already-graded cards.
4. Student totals, percentages, 1–4 scores, and letter grades update live as you score each card.

---

## Student ID Matching & Unmatched Alarms

PowerKey links each quiz response to a roster Student ID using a multi-step matching pipeline:
1. **Email Match:** Exact match against roster email addresses (highest priority).
2. **Period-Scoped Name Match:** Filters candidates by the quiz's `Period` column (if mapped) before comparing normalized names.
3. **Name Normalization & Fuzzy Matching:** Automatically handles `"Last, First"` vs. `"First Last"`, punctuation, capitalization, and minor spelling typos (configurable in **Settings** as *Strict*, *Balanced*, or *Lenient*).

### Resolving Unmatched Students
* If any submission cannot be matched, PowerKey displays a red **ALARM: Unmatched Student IDs Detected** banner on the **Results** tab and plays an audio cue.
* Click **Review Unmatched Now** to filter to unmatched rows, then click **Match / Enter ID** on any student row to select a match from your roster or type their **Student ID**, **Email**, and **Class/Period** by hand (with an option to save them directly into your permanent roster).

---

## PowerSchool (PowerTeacher Pro) Export & Import

### Export Formats on the Results Tab
* **Export PowerSchool CSV:** Generates a clean CSV containing `Student ID`, `Student Name`, and `Score` filtered by your selected class period.
* **Full CSV / Full Excel (`.xlsx`):** Exports complete results including Quiz Name, Roster Name, Email, Class, Points Earned, Points Possible, Percentage, Standards (1–4), Letter Grade, Security Flags, and per-question point breakdowns.
* **Copy Table:** Copies the filtered gradebook table as tab-separated text (`TSV`) for instant pasting into spreadsheets.

### Importing into PowerTeacher Pro
1. Log into **PowerSchool** and launch **PowerTeacher Pro**.
2. Open your class section and create an assignment with **Points Possible** matching PowerKey's total possible points (or `100` if exporting percentages). Assign an active **Category** and **Term** so PowerTeacher Pro auto-calculates overall course grades.
3. Open the assignment's **Scoresheet**, click the **Settings (Gear Icon)** in the top-right corner, and choose **Import Scores**.
4. Upload your exported `PowerSchool_Import_*.csv` file, map **Student Number** to `Student ID` and your assignment score column to `Score`, then click **Import** and **Save**.

---

## Settings & Multi-Class Roster Directory

Open the **Settings** tab to configure:
* **Fuzzy Name Matching Sensitivity:** *Strict*, *Balanced*, or *Lenient*.
* **Default Points Per New Question:** Sets the starting base point value when loading new quiz files.
* **Auto-Open Flashcard Grader:** Automatically opens the flashcard modal after grading when manual questions exist.
* **PowerSchool Score Column Format:** Choose **Raw Points Earned**, **Percentage (0–100)**, **1–4 Standards Scale (4, 3, 2, 1)**, or **Letter Grade (A, B, C, D, F)**.
* **1–4 Standards & Letter Grade Thresholds:** Customize the percentage cutoffs for `4 / A`, `3 / B`, `2 / C`, and `D` (with `< 2` mapped to `1`).
* **Unmatched Student ID Placeholder:** Exclude unmatched rows from PowerSchool CSV exports or include them labeled `UNMATCHED`.
* **Multi-Class Roster Directory:** Add new class periods, add individual students, remove students, delete outdated classes, or export saved rosters as `.xlsx` or `.csv`.

---

## Portable `.pwrkey` Backups, Offline Caching & Auto-Updates

* **`.pwrkey` Portable Config Packages:** Exported with **CRC32 + FNV-1a 64-bit checksums** and **XOR parity blocks** capable of repairing single-block file corruption on import.
* **Offline Browser Cache & Auto-Updates:** PowerKey uses a Network-First Service Worker and the browser Cache API to store the app locally for offline classroom use, check for updates automatically when online, and carry over all saved `localStorage` configs and rosters.
* **Standalone Offline `.html` Snapshot:** Click **Save Offline .html (With Configs)** in **Settings** to download a self-contained `.html` file with your current settings, question rules, and rosters embedded inside `<script id="powerkey-embedded-snapshot">`.

---

## Mobile, Touch & Accessibility Controls

* **Mobile Bottom Navigation:** On screens narrower than `768px`, a fixed bottom bar provides large touch targets (`44px+`) for **Home**, **Guide**, **Grade**, **Settings**, and **Results**.
* **Touch Swipe Grading:** Inside the Flashcard Grader, swipe right for Full Credit or swipe left for `0 pts`.
* **Keyboard & Screen Reader Accessibility (WCAG):** Includes a **Skip to main content** link, semantic landmarks, ARIA tab roles, modal dialog attributes, live status toasts, high-contrast `:focus-visible` outlines, and `Escape` key dismissal for all modals.

---

## Reporting Bugs Safely (PII-Free Diagnostics)

1. Click **Report Issue** in the footer (or **Settings → Export Issue Ticket Info**).
2. PowerKey generates a **PII-scrubbed diagnostic snapshot** (`PWRKEY_ISSUE_V1`) with all student names, Student IDs, emails, rosters, and quiz responses stripped out.
3. Click **Download Issue .pwrkey** and **Copy Diagnostic JSON**, then open <https://github.com/airpioa/PowerKey/issues/new/choose> to attach the diagnostic file safely.
