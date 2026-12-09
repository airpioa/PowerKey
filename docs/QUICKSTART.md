# PowerKey Quick Start Guide

Get from a Google Form quiz to an imported **PowerSchool (PowerTeacher Pro)** gradebook column in under 3 minutes.

---

## Step 1: Create Your Quiz & Answer Key (1 Minute)

1. Open the **[PowerKey Google Forms Template](https://docs.google.com/forms/d/1BeYfDml1y_ktH1d9IDcJJ2mR89DE_KEYqdzI03FY4rk/template/preview)** and click **Use Template**.
   * *Tip:* The template is pre-configured for `Name (Last, First)` and `Period`. Leaving `Period` optional or omitting it works too—PowerKey can infer the period from your roster.
2. Add your quiz questions.
3. Preview/open the live form and submit **one response** with **`ANSWER`** typed into the **Name** field and all correct answers filled in.
4. Once students finish, export responses from Google Sheets / Forms as **`.xlsx`** or **`.csv`**.

---

## Step 2: Load Your PowerSchool Roster(s) (30 Seconds)

1. Open **PowerKey** and go to **Setup & Grade**.
2. Under **Step 2: Class Roster(s)**, upload your PowerSchool roster file(s) (`.xlsx` or `.csv`) containing **Student ID** and **Student Name** (plus optional **Email** and **Class/Period**).
   * You can upload a multi-tab Excel workbook (one tab per period) or multiple CSV files.
   * PowerKey saves your rosters locally in your browser so you only have to upload them once.

---

## Step 3: Upload Quiz Responses & Grade (1 Minute)

1. Under **Step 1: Quiz Responses**, upload your exported quiz responses (`.xlsx` or `.csv`).
2. PowerKey automatically detects the **`ANSWER`** row. *(If a student submitted a fake `ANSWER` row, PowerKey flags it so you can confirm your real key.)*
3. In **Step 3: Column Mapping, Grading Modes & Weights**:
   * Confirm the **Student Name Column** and **Answer Key Row**.
   * Adjust any question's **Grading Type** (e.g., `Auto`, `Multi-Select`, `Numeric ± Tolerance`, `Regex`, or `Manual (Flashcard Review)`), **Base Pts**, or **Weight (`x`)**.
4. Click **Grade Responses & Open Review**.
5. If you included open-ended questions set to **Manual (Flashcard Review)**, grade them rapidly in the Flashcard Grader using keys **`1`** (0 pts), **`2`** (Half Credit), or **`3`** (Full Credit), or swipe left/right on touchscreens.

---

## Step 4: Resolve Any Unmatched IDs & Export to PowerSchool (30 Seconds)

1. On the **Results** tab, check for any red **UNMATCHED** badges (e.g., if a student typed a nickname). Click **Match / Enter ID** to link them to a roster student or type their Student ID by hand.
2. Select a class period from the filter dropdown (or keep **All Classes / Periods** selected) and click **Export PowerSchool CSV**.
3. In **PowerTeacher Pro**:
   * Create the assignment with matching **Points Possible**.
   * Open the assignment's **Scoresheet**, click the **Settings (Gear Icon) → Import Scores**.
   * Upload the CSV, map **Student Number** to `Student ID` and the assignment score column to `Score`, and click **Import**.

---

## Next Steps

* Need detailed explanations of all 11 grading modes, `.pwrkey` backups, or offline caching? Read the **[Full User Manual](USER_MANUAL.md)**.
* Have a question about PowerSchool standards or auto-calculation? Check the **[FAQ](FAQ.md)**.
