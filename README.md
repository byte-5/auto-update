# 🚀 AnikSec Auto Update

<div align="center">

### ⚡ A Simple Interactive Linux Update Utility

**Automate your package update and upgrade process with Bash.**

[![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-blue?style=for-the-badge&logo=kalilinux)](https://www.kali.org/)
[![Language](https://img.shields.io/badge/Language-Bash-green?style=for-the-badge&logo=gnubash)](https://www.gnu.org/software/bash/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

**Created by AnikSec**

</div>

---

## 🖥️ About The Project

AnikSec Auto Update is a lightweight Bash utility designed to simplify package management on Kali Linux and other Debian-based distributions.

It provides an interactive terminal interface where users can choose whether to upgrade or update their system, with automatic root permission handling.

## ✨ Features

- 🎨 Colored terminal interface.
- 🔐 Automatic root privilege detection.
- ⚡ Sudo permission request.
- 📦 Interactive package upgrade.
- 🔄 Interactive package update.
- ⏭️ Skip upgrade and proceed to update.
- ✅ Success and failure messages.
- ❌ Invalid input handling.

## 🛠️ Requirements

- Linux operating system.
- Bash shell.
- APT package manager.
- Sudo privileges.

## 📥 Installation

**1. Clone the repository**

```bash
git clone https://github.com/byte-5/auto-update.git
```

**2. Enter the project directory**

```bash
cd auto-update
```

**3. Make the script executable**

```bash
chmod +x atuo-update
```

**4. Run the utility**

```bash
./atuo-update
```

## 📸 Screenshots

<!-- Add your screenshots inside the screenshots/ directory -->

### 🏠 Welcome Interface

![Welcome](screenshots/welcome.png)

### 📦 Update & Upgrade

![Update](screenshots/update.png)

### 🔐 Permission Handling

![Permission](screenshots/permission.png)

## 📂 Project Structure

```text
auto-update/
├── atuo-update
├── README.md
├── LICENSE
└── screenshots/
    ├── welcome.png
    ├── update.png
    └── permission.png
```

## ⚙️ How It Works

1. Checks whether the script is running with root privileges.
2. Requests sudo permission if necessary.
3. Displays interactive update and upgrade options.
4. Executes the selected APT operation.
5. Checks command exit status.
6. Displays the result.

## ⚠️ Disclaimer

This project is created for educational purposes.

Review scripts before executing them with root privileges. Package upgrades can modify installed software and system components.

## 🗺️ Future Improvements

- [ ] Refactor repeated code using Bash functions.
- [ ] Improve input validation.
- [ ] Add better error handling.
- [ ] Add system update logs.
- [ ] Add version information.

## 👨‍💻 Author

**AnikSec**

Learning Linux, Bash scripting, cybersecurity and automation.

🔗 GitHub: https://github.com/byte-5

---

<div align="center">

### ⭐ If you find this project useful, consider giving it a star!

**Built with ❤️ and Bash**

</div>

