# Contributing to PowerKey

Thank you for your interest in contributing to **PowerKey** (<https://github.com/airpioa/PowerKey/>)! PowerKey is a browser-based quiz grader, flashcard reviewer, and Student ID matcher built for **PowerSchool (PowerTeacher Pro)** with zero server uploads.

## 🔒 Student Data Privacy Rule (Important)

**Never commit, upload, or attach real student data**—including real student names, PowerSchool Student IDs, emails, class rosters, or actual quiz submissions—in issues, pull requests, or test fixtures. Always use synthetic/sample data (such as `test_quiz_responses.csv` and `test_multiclass_roster.csv`).

## 🐛 Reporting Bugs

1. Check if a similar issue already exists in the [PowerKey Issue Tracker](https://github.com/airpioa/PowerKey/issues).
2. Open a new ticket via [PowerKey Issue Templates](https://github.com/airpioa/PowerKey/issues/new/choose) and select **Bug Report**.
3. In PowerKey, click **Report Issue** (or **Settings → Export Issue Ticket Info**) to copy the anonymized diagnostic JSON and download the PII-free `.pwrkey` diagnostic file to attach.
4. Include your browser/OS details, steps to reproduce, and what happened vs. what you expected.

## 💡 Suggesting Features or Improvements

Have an idea for a new grading mode, PowerSchool export option, roster matcher enhancement, or accessibility improvement?

1. Open [PowerKey Issue Templates](https://github.com/airpioa/PowerKey/issues/new/choose) and choose **Feature Request**.
2. Describe the classroom or PowerTeacher Pro workflow problem and how the proposed feature would solve it.

## 🛠️ Making Code or Documentation Changes

1. Fork or clone <https://github.com/airpioa/PowerKey/>.
2. Make your edits cleanly and test your changes directly in a browser (including mobile/touch viewports, keyboard navigation, and offline mode).
3. Run through the steps in `TESTING_CHECKLIST.md` to verify roster loading, `ANSWER` key / spoof detection, grading modes, flashcard grading, unmatched ID alerts, and CSV/Excel exports.
4. Ensure no sensitive student records or credentials are included in your commits.

## 📄 License

By contributing to PowerKey, you agree that your contributions will be licensed under the repository's **CC BY-NC 4.0** license (<https://github.com/airpioa/PowerKey?tab=License-1-ov-file>).
