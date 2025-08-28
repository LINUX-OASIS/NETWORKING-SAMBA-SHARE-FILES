#  Samba Share Manager  Samba Share Manager 📁✨

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
![Language](https://img.shields.io/badge/language-Bash-blue.svg)
![Compatibility](https://img.shields.io/badge/Compatibility-Debian%20/%20Ubuntu-orange.svg)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](https://github.com/LINUX-OASIS/NETWORKING-SAMBA-SHARE-FILES/pulls)
[![GitHub issues](https://img.shields.io/github/issues/LINUX-OASIS/NETWORKING-SAMBA-SHARE-FILES.svg)](https://github.com/LINUX-OASIS/NETWORKING-SAMBA-SHARE-FILES/issues)
[![GitHub stars](https://img.shields.io/github/stars/LINUX-OASIS/NETWORKING-SAMBA-SHARE-FILES.svg)](https://github.com/LINUX-OASIS/NETWORKING-SAMBA-SHARE-FILES/stargazers)

A powerful yet simple Bash script for creating, managing, and deleting secure Samba shares on Debian-based systems. It features a user-friendly terminal interface (TUI) powered by `whiptail` and streamlines the entire process, from dependency installation to QR code generation for quick client access.

<!-- Add a screenshot or GIF of the TUI in action and uncomment the line below -->
<!-- !TUI Demo -->

---

## 🚀 Features

*   **Interactive TUI Menu**: A clean, menu-driven interface using `whiptail` makes managing shares a breeze.
*   **Automatic Dependency Management**: Checks for required packages and automatically installs them if missing.
*   **Two Secure Share Modes**:
    1.  **Standard Share**: Creates a share accessible by the current logged-in system user.
    2.  **Custom User Share**: Creates a new, dedicated system user for the share for enhanced isolation and security.
*   **Secure by Default**: All shares are created with password protection (`guest ok = no`).
*   **Unique Share Names**: Automatically generates unique identifiers for each share to prevent conflicts.
*   **Instant QR Code Access**: Generates QR codes containing share credentials (name, user, password) for easy setup on mobile devices or other clients.
    *   Displays QR code directly in a compatible terminal.
    *   Saves a `.png` image of the QR code for later use.
*   **View & Manage**: Easily list all active share instances created by the script and view their details.
*   **Clean Deletion**: A robust deletion function that removes the share from `smb.conf`, cleans up info files, and even deletes the custom user associated with the share.
*   **Automatic Firewall Configuration**: Automatically configures `ufw` to allow Samba traffic.

---

## 🖥️ Compatibility

This script is designed for Debian-based Linux distributions that use the `apt` package manager. It is known to be compatible with:

*   **Debian**
*   **Ubuntu** (All official flavors)
*   **Linux Mint**
*   ...and other Debian derivatives.

---

## 🛠️ Prerequisites & Dependencies

The script relies on a few external tools to work its magic.

*   `samba`: The core Samba server suite.
*   `qrencode`: For generating QR codes.
*   `fim`: (Fbi IMproved) An image viewer for the framebuffer console, used to display the QR code image.
*   `zbar-tools`: Used for reading QR code data to display share info.

> **Note**
> The script will automatically check if these dependencies are installed and will attempt to install any that are missing using `sudo apt install`.

---

## ⚙️ Installation & Usage

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/LINUX-OASIS/NETWORKING-SAMBA-SHARE-FILES.git
    ```

2.  **Navigate to the directory:**
    ```bash
    cd NETWORKING-SAMBA-SHARE-FILES
    ```

3.  **Make the script executable:**
    ```bash
    chmod +x custom-NETWORKING-SAMBA-SHARE-FILES.sh
    ```

4.  **Run the script:**
    ```bash
    ./custom-NETWORKING-SAMBA-SHARE-FILES.sh
    ```

The script will launch its interactive menu, guiding you through the process of creating, viewing, or deleting Samba shares.

---

## 📜 License

This project is licensed under the GNU General Public License v3.0. See the LICENSE file for details.

---

## 💬 Contributing

[Pull requests](https://github.com/LINUX-OASIS/NETWORKING-SAMBA-SHARE-FILES/pulls), [issues](https://github.com/LINUX-OASIS/NETWORKING-SAMBA-SHARE-FILES/issues), and suggestions are warmly welcomed!

For major changes, please open an issue first to discuss what you would like to change. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 🌐 Links

*   [Report an Issue](https://github.com/LINUX-OASIS/NETWORKING-SAMBA-SHARE-FILES/issues)
*   [Submit a Pull Request](https://github.com/LINUX-OASIS/NETWORKING-SAMBA-SHARE-FILES/pulls)
*   [View Releases](https://github.com/LINUX-OASIS/NETWORKING-SAMBA-SHARE-FILES/releases)
*   [Project Wiki](https://github.com/LINUX-OASIS/NETWORKING-SAMBA-SHARE-FILES/wiki)

---

## 🧙‍♂️ Maintainer

*   [**LINUX-OASIS**](https://github.com/LINUX-OASIS)

---
