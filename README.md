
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
```

Create the base folders:

```bat
mkdir D:\flutter_tools
mkdir D:\flutter_tools\projects
mkdir D:\flutter_tools\pub-cache
```

---

## 🧰 3. Software Installed

| No. | 🧩 Software | 🎯 Purpose |
|---|---|---|
| 1 | 📝 Visual Studio Code | Code editor |
| 2 | 🌿 Git for Windows | Needed by Flutter to download and update itself |
| 3 | 🐦 Flutter SDK (stable) | App and website framework (Dart SDK included) |
| 4 | 🔌 VS Code extensions: Flutter and Dart | Run, debug and hot reload from VS Code |
| 5 | ☕ JDK 17 (Eclipse Temurin) | Needed by the Android build tools |
| 6 | 🤖 Android SDK command-line tools | Android SDK without Android Studio |

![Git](https://img.shields.io/badge/Git-2.56.1-F05032?style=for-the-badge&logo=git&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-1.149.1-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-3.50.2-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3.14.2-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Java](https://img.shields.io/badge/JDK-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Android](https://img.shields.io/badge/Android%20SDK-36-3DDC84?style=for-the-badge&logo=android&logoColor=white)

> [!NOTE]
> **Not installed on purpose**
> - 🚫 **Android Studio**: about 1.5 GB and too heavy for 4 GB RAM.
> - 🚫 **Visual Studio (Desktop development with C++)**: only needed for Windows desktop apps, which I do not build.

---

## 📝 Step 1: Install Visual Studio Code

1. Download the Windows installer from [code.visualstudio.com](https://code.visualstudio.com).
2. On **Select Destination Location**, choose a folder on drive D.
3. On **Select Additional Tasks**, tick:
   - ✅ Add "Open with Code" action to Windows Explorer file context menu
   - ✅ Add "Open with Code" action to Windows Explorer directory context menu
   - ✅ Register Code as an editor for supported file types
   - ✅ **Add to PATH** (important, so `code .` works)
4. Click **Install**.

Verify:

```bat
code --version
```

---

## 🌿 Step 2: Install Git for Windows

Download from [git-scm.com](https://git-scm.com) and choose these options:

| 🖥️ Installer screen | ✅ Option selected |
|---|---|
| Install location | A folder on drive D |
| Select Components | Default |
| Default editor | Use Visual Studio Code as Git's default editor |
| Initial branch name | Override, then type `main` |
| PATH environment | Git from the command line and also from 3rd-party software |
| SSH executable | Use bundled OpenSSH |
| HTTPS transport backend | Use the OpenSSL library |
| Line ending conversions | Checkout Windows-style, commit Unix-style |
| Terminal emulator | Use MinTTY (default) |
| git pull behavior | Fast-forward or merge (default) |
| Credential helper | Git Credential Manager (default) |
| Extra options | Default |

Verify:

```bat
git --version
```

![Git and VS Code versions](images/01-git-vscode-versions.png)

---

## 🐦 Step 3: Download the Flutter SDK

My first attempt used a full clone and failed because of a connection reset. The Flutter history is very large, so I used a **shallow clone**, which downloads only the latest stable version and is much more reliable.

If a half-downloaded folder exists, delete it first:

```bat
rmdir /s /q D:\flutter_tools\flutter
```

Then clone:

```bat
git clone https://github.com/flutter/flutter.git -b stable --depth 1 D:\flutter_tools\flutter
```

Optional settings for an unstable connection:

```bat
git config --global http.postBuffer 524288000
git config --global http.version HTTP/1.1
```

![Flutter clone](images/02-flutter-clone.png)

---

## ☕ Step 4: Install JDK 17

1. Download **Eclipse Temurin 17 (LTS)**, Windows x64, `.msi`, from [adoptium.net](https://adoptium.net).
2. On the **Custom Setup** screen:
   - ✅ Enable **Set JAVA_HOME variable**
   - ✅ Enable **Add to PATH**
   - 📁 Change the install folder to `D:\flutter_tools\jdk17`
3. Open a **new** Command Prompt and verify:

```bat
java -version
echo %JAVA_HOME%
```

> [!WARNING]
> On my machine `java` was **not recognized** after installation, so I set `JAVA_HOME` and the `Path` entry manually (see [Environment Variables](#-environment-variables)).

![Java version](images/05-java-version.png)

---

## 🤖 Step 5: Install the Android SDK without Android Studio

1. Open [developer.android.com/studio](https://developer.android.com/studio) and scroll to **"Command line tools only"**. Download the Windows file `commandlinetools-win-XXXXXXX_latest.zip` (about 150 MB).
2. Create the folders:

```bat
mkdir D:\flutter_tools\android-sdk
mkdir D:\flutter_tools\android-sdk\cmdline-tools
mkdir D:\flutter_tools\android-sdk\cmdline-tools\latest
```

3. Extract the zip and copy the **contents** of its `cmdline-tools` folder (`bin`, `lib`, `NOTICE.txt`, `source.properties`) into `D:\flutter_tools\android-sdk\cmdline-tools\latest`.
4. Confirm:

```bat
dir D:\flutter_tools\android-sdk\cmdline-tools\latest\bin\sdkmanager.bat
```

5. Set `ANDROID_HOME` (see [Environment Variables](#-environment-variables)), open a new Command Prompt and install the components:

```bat
D:\flutter_tools\android-sdk\cmdline-tools\latest\bin\sdkmanager.bat --sdk_root=D:\flutter_tools\android-sdk "platform-tools" "platforms;android-36" "build-tools;36.0.0"
```

Type `y` to accept the licenses.

6. Tell Flutter where the SDK is:

```bat
flutter config --android-sdk D:\flutter_tools\android-sdk
flutter doctor --android-licenses
```

> [!CAUTION]
> **Do not download** the 1.5 GB Android Studio packages shown at the top of the download page. Only the **"Command line tools only"** zip is needed.

![Android command-line tools folder](images/06-android-cmdline-tools-folder.png)

---

## 🔌 Step 6: VS Code Extensions

1. Open VS Code and press `Ctrl + Shift + X`.
2. Search for **Flutter** (publisher: Dart Code) and install it. The **Dart** extension installs automatically.

---

## 🔑 Environment Variables

Open: Windows key, type **Edit environment variables for your account**, press Enter. All of these are **User variables**.

| 🏷️ Variable | 📁 Value |
|---|---|
| `Path` (add new entries) | `D:\flutter_tools\flutter\bin` and `%JAVA_HOME%\bin` |
| `PUB_CACHE` | `D:\flutter_tools\pub-cache` |
| `JAVA_HOME` | `D:\flutter_tools\jdk17` |
| `ANDROID_HOME` | `D:\flutter_tools\android-sdk` |

**How to add a Path entry**

1. Select `Path` under User variables and click **Edit**.
2. Click **New**, type the folder path, click **OK**.
3. Click **OK** on every window.
4. 🔄 **Close all old Command Prompt windows and open a new one.**

> [!IMPORTANT]
> Old Command Prompt windows do not see new variables. Always open a new one after changing them.

Verify:

```bat
echo %PUB_CACHE%
echo %JAVA_HOME%
echo %ANDROID_HOME%
java -version
flutter --version
```

![Environment variables](images/03-environment-variables.png)

---

## 🩺 Step 7: Verify with flutter doctor

```bat
flutter --version
flutter doctor
flutter config --enable-web
start ms-settings:developers
```

Turn on **Developer Mode** in the Settings window that opens (needed for packages on Windows).

**My final `flutter doctor` result**

```diff
+ [√] Flutter (Channel stable, 3.50.2)
+ [√] Windows Version (10 Pro 64-bit, 22H2)
+ [√] Android toolchain (Android SDK version 36.0.0)
+ [√] Chrome - develop for the web
+ [√] Connected device
+ [√] Network resources
- [X] Visual Studio (not installed on purpose, only needed for Windows desktop apps)
```

| 🔎 Check | 🚦 Status |
|---|---|
| Flutter (stable 3.50.2) | 🟢 OK |
| Android toolchain (SDK 36.0.0) | 🟢 OK |
| Chrome (web) | 🟢 OK |
| Connected device | 🟢 OK |
| Visual Studio (Windows desktop apps) | 🟡 Skipped on purpose |

![Flutter version](images/04-flutter-version.png)

![Flutter doctor](images/07-flutter-doctor.png)

---

## 🚀 Create and Run a Project

> [!IMPORTANT]
> Use `cd /d` to change drive and folder together. A plain `cd D:\...` does **not** switch drives in Windows. This mistake created my first project on drive C.

```bat
cd /d D:\flutter_tools\projects
flutter create my_app
cd my_app
code .
```

For a web-only project:

```bat
flutter create --platforms=web link_scanner
```

In the VS Code terminal (`Ctrl + ~`) check that the prompt starts with `PS D:\flutter_tools\projects\...`, then run:

```bat
flutter run -d chrome
```

Use `-d edge` for Microsoft Edge.

| ⌨️ Key | ⚡ Action |
|---|---|
| `r` | 🔥 Hot reload |
| `R` | 🔄 Hot restart |
| `q` | 🛑 Quit |

**Moving a project that was created on the wrong drive** (close VS Code first):

```bat
robocopy C:\Users\AYAz\link_scanner D:\flutter_tools\projects\link_scanner /E /MOVE
cd /d D:\flutter_tools\projects\link_scanner
flutter clean
flutter pub get
flutter run -d chrome
```

![my_app running in Chrome](images/08-my-app-chrome.png)

---

## 📱 Run on a Real Android Phone

1. Phone: **Settings, About phone**, tap **Build number** 7 times.
2. Open **Developer options** and enable **USB debugging**.
3. Connect with a **data-capable USB cable** and tap **Allow** on the USB debugging prompt.
4. Run:

```bat
flutter devices
cd /d D:\flutter_tools\projects\my_app
flutter run
```

If several devices are connected, choose the phone with `flutter run -d <device-id>`.

> [!NOTE]
> The first Android build downloads Gradle and dependencies (several GB, 10 to 20 minutes). To keep these on drive D, create a user variable `GRADLE_USER_HOME` with the value `D:\flutter_tools\gradle-home`.

![Running on a real phone](images/10-real-phone-run.png)

---

## 🔒 Projects Built So Far

### 🔢 my_app: first Flutter app

A counter app to learn the basics: widgets, `StatelessWidget`, `StatefulWidget` and `setState`, running on Chrome.

### 🛡️ link_scanner: phishing link analyzer

A security web app that analyzes a URL and shows a risk score with explanations. It checks for:

- 🔓 Missing HTTPS
- 🔢 IP address instead of a domain name
- ✉️ `@` symbol in the link
- 🔤 Punycode (look-alike) domains
- 🌐 Too many subdomains or hyphens
- 🚪 Unusual ports and very long URLs
- ⚠️ High-abuse domain endings and URL shorteners
- 🎭 Brand impersonation (for example a fake `paypal` domain)
- 🔑 Sensitive keywords such as `login`, `verify`, `bank`

**✨ Features:** dark gradient UI, animated risk gauge, severity icons, recent scans, clipboard paste.

| 🚦 Risk level | 🎯 Score |
|---|---|
| 🟢 Low Risk | 0 to 29 |
| 🟡 Suspicious | 30 to 59 |
| 🔴 High Risk | 60 to 100 |

> [!WARNING]
> **Limitation:** This tool estimates risk from the structure of the link only. A low score does not guarantee a link is safe. The link is never opened or sent to any server. A future version will use a backend with a reputation API (for example VirusTotal) so the API key stays hidden on the server.

Source file: [`projects/link_scanner/lib/main.dart`](projects/link_scanner/lib/main.dart)

![Link Scanner UI](images/09-link-scanner-ui.png)

---

## 📋 Command Quick Reference

| ⌨️ Command | 📄 What it does |
|---|---|
| `git --version` | Check Git |
| `code --version` | Check VS Code |
| `code .` | Open the current folder in VS Code |
| `java -version` | Check Java |
| `flutter --version` | Show Flutter and Dart versions |
| `flutter doctor` | Check the whole setup |
| `flutter config --enable-web` | Enable web support |
| `flutter config --android-sdk <path>` | Set the Android SDK location |
| `flutter create <name>` | Create a new project |
| `flutter pub get` | Download project packages |
| `flutter clean` | Delete old build files |
| `flutter devices` | List available run targets |
| `flutter run -d chrome` | Run on Chrome |
| `flutter run` | Run on the connected phone |
| `flutter build web` | Build a website into `build\web` |
| `cd /d D:\path` | Change folder and drive together |

---

## 🔧 Problems Faced and Solutions

| 🐞 Problem | 🔍 Cause | ✅ Solution |
|---|---|---|
| `RPC failed; curl 56 Connection was reset` during `git clone` | Power or internet interruption on a very large download | Delete the folder and clone with `--depth 1` |
| `java` is not recognized | `JAVA_HOME` and `Path` were not set by the installer | Set them manually, then open a new Command Prompt |
| Project created in `C:\Users\...` instead of drive D | `cd D:\...` does not switch drives | Use `cd /d D:\...` or move it with `robocopy` |
| Unsure which download to pick on the Android page | The page lists Android Studio packages first | Use only "Command line tools only" |
| Red cross for Android toolchain | Android SDK not installed yet | Install command-line tools and run `flutter config --android-sdk` |
| Red cross for Visual Studio | Only needed for Windows desktop apps | Ignored on purpose |

---

## 📸 Screenshots Path Guide

Screenshots are loaded from the `images` folder next to this `README.md`.

**Recommended repository layout**

```text
flutter-dev-setup/
    README.md
    images/
        profile-picture.png
        01-git-vscode-versions.png
        02-flutter-clone.png
        03-environment-variables.png
        04-flutter-version.png
        05-java-version.png
        06-android-cmdline-tools-folder.png
        07-flutter-doctor.png
        08-my-app-chrome.png
        09-link-scanner-ui.png
        10-real-phone-run.png
    projects/
        my_app/
        link_scanner/
```

**Local path on my computer**

```text
D:\flutter_tools\projects\flutter-dev-setup\images\
```

| 🖼️ File name | 📷 What to capture |
|---|---|
| `profile-picture.png` | The profile picture (shown at the top) |
| `01-git-vscode-versions.png` | `git --version` and `code --version` output |
| `02-flutter-clone.png` | The finished `git clone` command |
| `03-environment-variables.png` | The environment variables window |
| `04-flutter-version.png` | `flutter --version` output |
| `05-java-version.png` | `java -version` output |
| `06-android-cmdline-tools-folder.png` | Explorer showing `cmdline-tools\latest\bin` |
| `07-flutter-doctor.png` | `flutter doctor` output |
| `08-my-app-chrome.png` | The counter app running in Chrome |
| `09-link-scanner-ui.png` | The Link Scanner result screen |
| `10-real-phone-run.png` | The app running on the real phone |

> [!TIP]
> - Use lowercase file names with hyphens and **no spaces**.
> - Use forward slashes (`images/name.png`) in Markdown, even on Windows.
> - If a picture shows as broken on GitHub, check the file name, the letter case and the folder name.

---

## 👤 Author

<div align="center">

**Muhammad Ayaz**

🛡️ Cybersecurity &nbsp;|&nbsp; 🔍 SOC &nbsp;|&nbsp; 📋 GRC &nbsp;|&nbsp; 🧪 App Tester &nbsp;|&nbsp; 📱 App Development

[![GitHub](https://img.shields.io/badge/GitHub-ayazarshad64--ops-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ayazarshad64-ops)

💙 This guide is based on my own hands-on learning. Feel free to use it, and corrections or suggestions are welcome.

</div>
