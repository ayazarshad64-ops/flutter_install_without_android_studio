<div align="center">

<img src="images/profile-picture.png" alt="Muhammad Ayaz" width="260">

# 🚀 Flutter and Dart Setup on a Low-Spec Windows Laptop

### 💙 Build apps and websites with VS Code, without Android Studio

**🛡️ Cybersecurity &nbsp;|&nbsp; 🔍 SOC &nbsp;|&nbsp; 📋 GRC &nbsp;|&nbsp; 🧪 App Tester &nbsp;|&nbsp; 📱 App Development**

![Flutter](https://img.shields.io/badge/Flutter-3.50.2-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.14.2-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-Editor-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-10-0078D6?style=for-the-badge&logo=windows&logoColor=white)

![RAM](https://img.shields.io/badge/RAM-4%20GB-e11d48?style=flat-square)
![Android Studio](https://img.shields.io/badge/Android%20Studio-Not%20Needed-22c55e?style=flat-square)
![Emulator](https://img.shields.io/badge/Emulator-Not%20Used-f59e0b?style=flat-square)
![Drive](https://img.shields.io/badge/Installed%20On-D%20Drive-8b5cf6?style=flat-square)

</div>

---

## 👋 Introduction

Hi, I am **Muhammad Ayaz**, a cybersecurity learner interested in **SOC, GRC, application testing and app development**.

To build my own security tools (such as link scanners and attack detection apps), I decided to learn app and web development with **Flutter and Dart**. My laptop is a low-spec machine with **4 GB RAM and a 128 GB SSD**, so the usual setup with Android Studio and an emulator is too heavy.

This repository documents my complete, self-learned setup from A to Z:

- 🧰 Which software I installed and in what order
- ✅ Which options I selected during each installation
- 🔑 Which environment variables I set and why
- ⌨️ Which commands I used to create and run my first projects
- 🔧 The real problems I faced and how I solved them

> [!TIP]
> Everything is installed on **drive D** so that drive C stays light and my tools stay safe if Windows has a problem. I hope this guide helps other students who have a low-end computer.

---

## 📚 Table of Contents

1. [💻 System Overview](#-1-system-overview)
2. [📁 Folder Structure on Drive D](#-2-folder-structure-on-drive-d)
3. [🧰 Software Installed](#-3-software-installed)
4. [📝 Step 1: Install Visual Studio Code](#-step-1-install-visual-studio-code)
5. [🌿 Step 2: Install Git for Windows](#-step-2-install-git-for-windows)
6. [🐦 Step 3: Download the Flutter SDK](#-step-3-download-the-flutter-sdk)
7. [☕ Step 4: Install JDK 17](#-step-4-install-jdk-17)
8. [🤖 Step 5: Install the Android SDK without Android Studio](#-step-5-install-the-android-sdk-without-android-studio)
9. [🔌 Step 6: VS Code Extensions](#-step-6-vs-code-extensions)
10. [🔑 Environment Variables](#-environment-variables)
11. [🩺 Step 7: Verify with flutter doctor](#-step-7-verify-with-flutter-doctor)
12. [🚀 Create and Run a Project](#-create-and-run-a-project)
13. [📱 Run on a Real Android Phone](#-run-on-a-real-android-phone)
14. [🔒 Projects Built So Far](#-projects-built-so-far)
15. [📋 Command Quick Reference](#-command-quick-reference)
16. [🔧 Problems Faced and Solutions](#-problems-faced-and-solutions)
17. [📸 Screenshots Path Guide](#-screenshots-path-guide)
18. [👤 Author](#-author)

---

## 💻 1. System Overview

| 🏷️ Item | 📄 Details |
|---|---|
| 🪟 Operating system | Windows 10 Pro 64-bit (22H2) |
| 🧠 RAM | 4 GB |
| 💾 Storage | 128 GB SSD (about 45 GB free on drive D) |
| 📝 Editor | Visual Studio Code |
| 🎯 Debug targets | Chrome / Edge (web) and a real Android phone over USB |
| 🚫 Emulator | Not used (too heavy for 4 GB RAM) |

> [!IMPORTANT]
> **My rule:** Flutter, the Android SDK, the JDK and the package cache are kept in folders with **no spaces** in the path, because spaces can cause random build errors.

---

## 📁 2. Folder Structure on Drive D

```text
D:\flutter_tools\
    flutter\          Flutter SDK (includes the Dart SDK)
    jdk17\            Java JDK 17 (Temurin)
    android-sdk\      Android SDK (command-line tools, platforms, build-tools)
        cmdline-tools\latest\bin\sdkmanager.bat
    pub-cache\        Dart and Flutter packages cache
    projects\         All Flutter projects
        my_app\
        link_scanner\
