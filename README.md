# 📱 DIVA Android App Vulnerability Walkthrough

## 🔍 Overview

This repository contains a **detailed security analysis and exploitation walkthrough** of the deliberately vulnerable Android application:

👉 **DIVA (Damn Insecure and Vulnerable App)** by Payatu

The goal of this project is to help:

* 🔐 Learn Android Pentesting
* 🛠 Understand real-world vulnerabilities
* 🚫 Avoid insecure coding practices

---

## ⚠️ Disclaimer

This project is strictly for **educational purposes only**.
Do NOT test these techniques on applications without proper authorization.

---

## 🧰 Tools Used

| Tool           | Purpose             |
| -------------- | ------------------- |
| Android Studio | Emulator & testing  |
| ADB            | Device interaction  |
| JADX           | Static Analysis |

 

---

## 📂 Repository Structure

```bash
see folder structure above
```

---

## 🚀 Quick Start

### 1. Clone Repo

```bash
git clone https://github.com/yourusername/diva-walkthrough.git
cd diva-walkthrough
```

---

### 2. Install APK

```bash
adb devices
adb install diva-beta.apk
```

---

### 3. Start Testing

* Open app
* Navigate to vulnerabilities
* Follow `/docs/part1.md`

---

## 🧪 Vulnerabilities Covered

| # | Vulnerability              | Severity |
| - | -------------------------- | -------- |
| 1 | Insecure Logging           | High     |
| 2 | Hardcoded Secrets          | Critical |
| 3 | Shared Preferences Storage | High     |
| 4 | SQLite Storage             | High     |
| 5 | Temp File Storage          | Medium   |
| 6 | External Storage           | Critical |
| 7 | SQL Injection              | Critical |
| 8 | Path Traversal             | High     |

---

## 📘 Walkthrough

👉 Full guide: `docs/part1.md`

Each vulnerability includes:

* 🔍 Root cause
* 💥 Exploitation
* ⚠️ Impact
* ✅ Fix

---

## 📸 Screenshots

Screenshots available in `/screenshots`

---

## 🧠 Key Learnings

* Never trust user input
* Never store sensitive data in plaintext
* Avoid hardcoded secrets
* Logs can leak critical data

---

## 🔐 Secure Coding Practices

* Use EncryptedSharedPreferences
* Implement input validation
* Use backend authentication
* Encrypt local databases

---

## 📚 Resources

* OWASP Mobile Top 10
* Android Security Docs

---

## 🚧 Part 2 Coming Soon

* IPC vulnerabilities
* Intent hijacking
* Deep linking issues

---

## ⭐ Contribute

Feel free to fork, improve, or add new findings.

---
