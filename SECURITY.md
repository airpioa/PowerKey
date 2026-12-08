# Security & Privacy Policy for PowerKey

## 🛡️ Reporting a Security Vulnerability

If you discover a security vulnerability, data-leak risk, or flaw in **PowerKey** (<https://github.com/airpioa/PowerKey/>), please report it responsibly so it can be resolved before public exploitation:

1. **GitHub Security Advisories (Preferred):** If Private Vulnerability Reporting is enabled on <https://github.com/airpioa/PowerKey/>, submit a draft advisory through the **Security** tab.
2. **GitHub Issues (Non-Sensitive / General Bugs):** For non-exploitable bugs or general issues, open an issue via <https://github.com/airpioa/PowerKey/issues/new/choose> and attach your PII-free `.pwrkey` diagnostic file. Please avoid posting exploit payloads or sensitive school/district details publicly.

When reporting a vulnerability, please include:
* The PowerKey version (`APP_VERSION` shown in the offline/cache status badge) and browser/OS details.
* A clear description of the issue and steps to reproduce it using synthetic/sample test data (never real student records).
* Any suggested fix or mitigation if available.

## 🔒 Zero-Server Architecture & Student Data Safety

* **100% Client-Side Execution:** PowerKey runs entirely inside your browser. Quiz spreadsheets, PowerSchool class rosters, student names, Student IDs, emails, and grades are processed locally and are **never** uploaded to a backend server.
* **Local Browser Storage & Caching:** Rosters, grading weights, and settings are stored in your browser's `localStorage` and Cache API. If you use a shared or public computer, click **Reset Config** and **Clear** on your rosters when finished.
* **PII-Free Issue Diagnostics:** PowerKey's issue diagnostic export (`PWRKEY_ISSUE_V1`) strips student names, Student IDs, emails, roster entries, and quiz answers before generating `.pwrkey` or JSON diagnostic output.

## 📌 Supported Versions

Updates and security fixes are provided on the latest release/version of **PowerKey** at <https://github.com/airpioa/PowerKey/>. If you are running an older cached version or downloaded `.html` snapshot, PowerKey checks for updates when online and lets you upgrade while carrying over your saved settings and rosters.
