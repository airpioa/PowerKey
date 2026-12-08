# PowerKey End-to-End Test Plan

Use the synthetic sample files (`test_quiz_responses.csv` and `test_multiclass_roster.csv`) to test every feature of **PowerKey** without using real student records.

## 1. Multi-Class Roster Loading & Management

1. Open **Setup & Grade** → **Step 2: Class Roster(s)** and upload `test_multiclass_roster.csv`.
2. Confirm **6 students loaded** appears and classes `Period 1 (3)` and `Period 2 (3)` are shown.
3. Open **Settings** → **Multi-Class Roster Directory**, filter by `Period 1`, add/remove a fake test student, and export the roster as `.xlsx` or `.csv`.

## 2. Fake `ANSWER` Key Detection & Spoofer Reporting

1. Upload `test_quiz_responses.csv` in **Step 1: Quiz Responses**.
2. Confirm the **Multiple or Suspicious ANSWER Keys Detected** modal opens automatically showing both Row #2 (`teacher@school.edu`) and Row #3 (`sneaky.student@school.edu`).
3. Select Row #2 (`teacher@school.edu`) as the real key and click **Confirm Selection**.
4. After grading, confirm the amber **SECURITY REPORT: 1 Fake ANSWER Key Submission(s) Flagged** banner appears on the **Results** dashboard and Row #3 is tagged `⚠️ FAKE KEY ATTEMPT`.

## 3. All 11 Grading Modes, Regex & Weights

Verify the grading modes and weights for the question columns in `test_quiz_responses.csv`:

* **Q1 Multiple Choice (Case Insensitive):** `Auto (Ignore Case)` | Base: `1` | Weight: `1`
* **Q2 Exact Code (Case Sensitive):** `Exact Match (Case-Sensitive)` | Base: `1` | Weight: `1` *(Carlos Rivera's `dna-2026` scores `0`)*
* **Q3 Multi-Select Partial:** `Multi-Select (Partial Credit)` | Base: `3` | Weight: `1` *(Carlos gets `2/3`, Jordan gets `0/3` after wrong-choice penalty)*
* **Q4 Multi-Select Exact:** `Multi-Select (All-or-Nothing)` | Base: `2` | Weight: `1` *(Elena's `"South, North"` gets `2/2`)*
* **Q5 Contains Any Keyword:** `Contains Any Keyword` | Base: `1` | Weight: `1`
* **Q6 Contains All Keywords:** `Contains All Keywords` | Base: `2` | Weight: `1` *(Carlos gets `0/2` because `"light"` is missing)*
* **Q7 Numeric Tolerance (Target 100):** `Numeric (± Tolerance)` | `± Tol: 2.5` | Base: `2` | Weight: `1.5` *(Effective `3 pts`; Carlos's `102.5` passes, Jordan's `95` fails)*
* **Q8 Regex Pattern (Ignore Case):** `Regex Pattern (Ignore Case)` (`/^(H2O|water)$/i`) | Base: `1` | Weight: `1` *(Matches `h2o`, `Water`, `H2O`)*
* **Q9 Regex Exact Case:** `Regex Pattern (Case-Sensitive)` (`/^BIO-\d{3}$/`) | Base: `1` | Weight: `1` *(Matches `BIO-104`, rejects lowercase `bio-104`)*
* **Q10 Short Answer (Flashcard Review):** `Manual (Flashcard Review)` | Base: `4` | Weight: `1`
* **Q11 Reflection (Completion Credit):** `Completion Credit` | Base: `1` | Weight: `1`

## 4. Flashcard Grader, Touch & Keyboard Shortcuts

1. Click **Grade Responses & Open Review**.
2. Confirm the **Flashcard Grader** modal launches for **Q10 Short Answer**.
3. Test keys `3` (Full Credit), `2` (Half Credit), `1` (0 pts), custom points, and touch swipe left/right on mobile/touch viewports to verify live score recalculation.

## 5. Unmatched Student Alarm, PowerSchool CSV & Issue `.pwrkey` Export

1. Confirm **Alex Mystery** triggers the red **ALARM: Unmatched Student IDs Detected** banner and audio cue; match or hand-type an ID in the student modal.
2. Click **Export PowerSchool CSV** on the **Results** tab and verify clean `Student ID`, `Student Name`, and `Score` output.
3. Click **Report Issue** in the footer, click **Download Issue .pwrkey** to generate `PowerKey_Issue_Diagnostic_*.pwrkey` (zero student PII), and verify **Open GitHub Issue Templates** links to `https://github.com/airpioa/PowerKey/issues/new/choose`.
