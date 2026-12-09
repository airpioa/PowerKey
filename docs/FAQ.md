# PowerKey Frequently Asked Questions (FAQ)

## General & PowerSchool Integration

### What is PowerKey?
**PowerKey** (<https://github.com/airpioa/PowerKey/>) is a browser-based automated quiz grader, flashcard short-answer reviewer, and multi-class Student ID matcher built for **PowerSchool (PowerTeacher Pro)**. It runs completely inside your web browser with zero server uploads.

### Do I need to ask for "Period" on my quiz form?
No. Leaving **Period** off the form is fine—PowerKey automatically infers each student's class/period from your saved PowerSchool rosters when it matches their name or email. Asking for **Period** is optional and mostly helpful if two different classes share students with the exact same name. You can also start from the [PowerKey Google Forms Template](https://docs.google.com/forms/d/1BeYfDml1y_ktH1d9IDcJJ2mR89DE_KEYqdzI03FY4rk/template/preview), which is pre-configured for `Last, First` name and `Period`.

### How do I import exported scores into PowerSchool (PowerTeacher Pro)?
1. In **Results**, choose your class period (or all classes) and click **Export PowerSchool CSV** to download a CSV with `Student ID` and `Score`.
2. In **PowerTeacher Pro**, open your class section and create the assignment with matching **Points Possible**.
3. On the scoresheet, click the **Settings (Gear Icon)** in the top-right corner and select **Import Scores**.
4. Upload your exported `.csv`, map the student identifier to `Student ID` and the assignment column to `Score`, and click **Import**.

### How do I make PowerSchool auto-populate and calculate grades after importing?
When you import `Student ID` and `Score` into **PowerTeacher Pro**, PowerTeacher Pro automatically populates the scoresheet cells and recalculates student totals—as long as the assignment and grading setup are configured properly:
* **Match Points Possible to PowerKey's Total Possible:** When creating the assignment in PowerTeacher Pro, set **Points Possible** (and **Score Type**—typically **Points** or **Percentage**) to match the total possible points shown in PowerKey's **Setup & Grade** or **Results** view. PowerTeacher Pro automatically calculates each assignment percentage (`Score / Points Possible`) and applies any point weight/multiplier.
* **Assign an active Grade Category & Term:** Make sure the assignment is assigned to a category (such as *Quizzes* or *Assessments*) and the active reporting term so PowerTeacher Pro automatically rolls it into category totals and the overall course grade.
* **Use PowerKey's formula/format matching:** In **Settings → PowerSchool Export Formatting**, choose **Raw Points Earned** when importing into a points-based assignment column, or **Percentage (0–100)** if your assignment is configured for percentage entry.
* **Verify Auto-Calculate / Save:** After clicking **Import**, check that the assignment has **Count in Final Grade** enabled (and isn't left as a draft/unscored placeholder) and click **Save** on the scoresheet so all student averages and final grades refresh immediately.

### Can I export raw points, percentages, 1–4 standards, or letter grades?
Yes. In **Settings → PowerSchool Export Formatting**, you can choose **Raw Points Earned**, **Percentage (0–100)**, **1–4 Standards Scale (4, 3, 2, 1)**, or **Letter Grade (A, B, C, D, F)** and customize your percentage thresholds.

### What if my PowerSchool standards are not filled in?
If standards aren't filled in or linked in PowerTeacher Pro yet, you don't have to wait on them to grade and import scores:
* **Export points or percentages first:** In **Settings → PowerSchool Export Formatting**, set **PowerSchool Score Column Format** to **Raw Points Earned** or **Percentage (0–100)** so you can import numeric scores directly into your PowerTeacher Pro assignment column.
* **Use PowerKey's 1–4 calculation as a reference or override:** PowerKey still computes a `1–4` standards score and letter grade in the **Results** table using your threshold settings in **Settings** (default `90+` = `4`, `80+` = `3`, `70+` = `2`, below `70` = `1`), or you can export `1-4 Standards Scale (4, 3, 2, 1)` if your PowerSchool column expects `1–4` values.
* **Attach standards later in PowerTeacher Pro:** If your district requires standards to be attached to the assignment in PowerTeacher Pro, open the assignment edit screen in PowerTeacher Pro, link/select the standards (or enter standard scores directly on the Standards view once aligned), and re-import or save as needed.

### Can I export a single class period or all classes at once?
Yes. On the **Results** tab, use the **All Classes / Periods** dropdown to filter by a specific period or keep all classes selected, then click **Export PowerSchool CSV** (which names the file by class or `AllClasses`), **Full CSV**, or **Full Excel (.xlsx)**.

---

## Answer Key, Spoof Detection & Grading Modes

### How does the `ANSWER` key row work?
Submit one response on your quiz form with `ANSWER` in the Name column (or select any row manually under **Setup & Grade → Step 3 → Answer Key Row**). PowerKey treats that row as the grading key and excludes it from student scores.

### What happens if a student tries to submit a fake `ANSWER` key?
If multiple rows claim to be `ANSWER` (or look like a spoofed key), PowerKey flags the discrepancy, lets you pick the real teacher answer key, and displays a **SECURITY REPORT** on the **Results** tab showing which row, email, or timestamp attempted to submit a fake key.

### What grading modes and regex options are supported?
PowerKey supports:
* **Auto (Ignore Case)** and **Exact Match (Case-Sensitive)**
* **Regex Pattern (Ignore Case)** and **Regex Pattern (Case-Sensitive)** (supports `/pattern/flags` or raw regular expressions)
* **Multi-Select (Partial Credit)** (with penalty for wrong selections) and **Multi-Select (All-or-Nothing)**
* **Contains Any Keyword** and **Contains All Keywords**
* **Numeric (± Tolerance)**
* **Manual (Flashcard Review)** and **Completion Credit**

You can also set custom **Base Pts** and **Weight (`x`)** multipliers for each question.

### How do I change the point value or weight of a single question?
In **Setup & Grade → Step 3: Column Mapping, Grading Modes & Weights**, find the question row and edit **Base Pts** or **Weight (`x`)**. PowerKey automatically recalculates the question's effective points and the quiz's **Total Possible** badge, and saves your preferences for future quizzes with matching column headers.

---

## Student ID Matching & Flashcards

### What happens when a student's name doesn't match the roster?
If a student uses a nickname, misspells their name, or isn't in the loaded roster, PowerKey flags them as **UNMATCHED** and triggers an unmatched student alert so you don't accidentally skip them when exporting to PowerSchool. You can select a match from your roster or type their **Student ID**, **Email**, and **Class/Period** by hand in the student modal (with an option to save them directly into your roster).

### Can I adjust how strictly PowerKey matches names to my roster?
Yes. Go to **Settings → Grading & Name Matching → Fuzzy Name Matching Sensitivity** and choose **Strict**, **Balanced** (handles first/last swaps and minor typos), or **Lenient**.

### How does the Flashcard Grader work?
Questions set to **Manual (Flashcard Review)** open in a card-by-card review modal where you can grade open-ended answers using keys `1` (0 pts), `2` (Half Credit), or `3` (Full Credit), enter custom points, or swipe left/right on touchscreens.

---

## Offline Use, Privacy & Bug Reports

### Can I use PowerKey without an internet connection?
Yes. PowerKey caches itself in your browser using the Cache API and can also be saved as a standalone offline `.html` snapshot with your current settings and rosters embedded. When online, it checks for newer versions and carries over your saved configurations.

### How do I back up or move my settings and rosters to another computer or browser?
Click **Export .pwrkey** in **Setup & Grade** or **Backup All (.pwrkey)** in **Settings** to download a checksum-protected `.pwrkey` file, or click **Save Offline .html (With Configs)** to download a self-contained `.html` file with your settings and rosters embedded. On the new device or browser, open the file or click **Import .pwrkey** to restore everything.

### Is student data sent to a server?
No. All spreadsheet parsing, grading, roster matching, and exports run locally in your browser. See `SECURITY.md` for full details.

### How do I report a bug or request a feature?
Visit <https://github.com/airpioa/PowerKey/issues/new/choose> to pick the **Bug Report** or **Feature Request** template. For bug reports, use **Report Issue** in PowerKey to copy your PII-free diagnostic JSON and download an anonymized `.pwrkey` issue file to attach.
