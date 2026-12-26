![License](https://img.shields.io/badge/License-MIT-brightgreen)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6)
![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE)
![pywebview](https://img.shields.io/badge/UI-pywebview-555555)
![Inno Setup](https://img.shields.io/badge/Installer-Inno%20Setup-264B99)

# ⚡ OptiPC

OptiPC is an all-in-one optimization and maintenance application for Windows 10 and 11.
It brings system tweaks, cleaning, startup management, DNS settings and software installation together in a single interface.

> **Note:** the application interface is currently in French.

---

## ✨ Features

- 📊 **Dashboard:** hardware details and live CPU and RAM usage
- 🔧 **Tweaks:** 85 on/off settings plus one-click actions, filterable by Recommended, Gaming, Risky, CPU, RAM and GPU
- 🧰 **Utilities:** system repair, disk and network tools
- 🧹 **Cleaner:** temporary files, caches, crash reports and Recycle Bin
- 📦 **Debloat+:** remove Microsoft Store apps you do not use
- 🚀 **Apps:** install 38 popular programs through winget, sorted by category
- 🔄 **Updates:** recommended, default or disabled Windows Update policies
- 🌐 **DNS Manager:** Cloudflare, Google, OpenDNS, Quad9, AdGuard, automatic or custom DNS
- 🛟 **Restore:** view restore points and switch off active tweaks
- ⏻ **Startup:** enable or disable programs that start with Windows
- 💽 **Storage:** disk health and your largest files
- 🎨 **Settings:** system, light or dark theme, customizable gradients and animations

---

## 📖 How to Use

1. **Install** OptiPC with `OptiPC_Setup.exe` from the Releases page, then accept the administrator prompt.
2. **Create a restore point** first, in **Utilities** (*Point de restauration*).
3. **Open Tweaks** and start with the *Recommandé* settings. Apply a few at a time.
4. **Restart your PC** when a setting requires it.
5. **Clean your disk** in **Cleaner**: analyze (*Analyser*), select, then clean (*Nettoyer*). Deletion is permanent. Close your browsers first.
6. **Undo a setting** by turning its switch off.

### Badges

| Badge | Meaning |
|---|---|
| ⭐ Recommandé | Recommended for most users |
| 🎮 Gaming | Aimed at gaming |
| ✅ Sûr | Low risk |
| ⚠️ Prudence | Read the description first |
| ⛔ Risqué | Can reduce security or stability |

---

## ⚙️ How It Works

- The interface is written in HTML, CSS and JavaScript and displayed in a native window by **pywebview**.
- A **Python** backend carries out the actions through the Windows Registry, PowerShell and built-in Windows tools.
- Before a switch changes a registry value, the previous value is saved in `%LOCALAPPDATA%\OptiPC\sauvegarde.json`.
- Appearance preferences are saved in `%LOCALAPPDATA%\OptiPC\apparence.json`.

> **Important:** one-click action buttons are not covered by the automatic backup or by "Undo all". Some have a matching button to reverse them, others cannot be undone.

---

## 🧰 Helpful Tools

### Included in OptiPC

| Tool | Use it when |
|---|---|
| SFC and DISM | Windows files are corrupted |
| Check Disk | You suspect disk errors |
| TRIM / Optimize C: | Your drive needs maintenance |
| Flush DNS / Network reset | Websites or the connection fail |
| Memory Diagnostic | You experience crashes or blue screens |
| Battery Report | You want to check a laptop battery |

### Companion software

| Software | Purpose |
|---|---|
| HWiNFO | Temperatures and sensors |
| CPU-Z | Processor, memory and motherboard details |
| MSI Afterburner | Graphics card monitoring |
| Malwarebytes | Malware scanning |

---

## ⚠️ Safety

- OptiPC runs with **administrator rights** and modifies Windows settings. Use it at your own risk.
- Back up important files before making changes.
- Disabling BitLocker, core isolation or Windows updates exposes your computer. Avoid it unless you understand the consequences.
- Performance gains depend on your hardware and are often modest.
- The installer is not digitally signed, so Windows SmartScreen may display a warning. Download it only from this repository.

---

## 🛠️ Technologies Used

- Python (psutil, pywebview)
- HTML5, CSS3, JavaScript (Vanilla)
- PowerShell and the Windows Registry
- PyInstaller and Inno Setup

---

## 🚀 Development Process

The project was built iteratively: a first five-tab prototype, followed by a redesigned interface, additional tools, theme support and finally a Windows installer.

---

## 📚 What I Learned

- Building a desktop application with Python and web technologies
- Working safely with the Windows Registry and PowerShell
- Connecting a JavaScript interface to a Python backend
- Designing reversible system changes
- Packaging an application into an installer

---

## 📦 Getting Started

These steps are for running the project from its source code.

### 1. Clone the repository

```bash
git clone https://github.com/your-username/optipc.git
```

### 2. Open PowerShell

Navigate to the project folder:

```powershell
cd "C:\Users\YourName\Downloads\optipc"
```

### 3. Install dependencies

```powershell
python -m pip install pywebview psutil
```

### 4. Start the application

```powershell
python optipc_v7.py
```

To build the installer, run:

```powershell
.\Creer_setup.bat
```

The result is created in `sortie\OptiPC_Setup.exe`.

> **Note:** Python 3.12 or 3.13 is recommended. The app relies on Microsoft Edge WebView2, and app installation requires winget.

---

## 📁 Project Structure

```
optipc/
│
├── optipc_v2.py        # Core engine: tweaks, backup, cleaner
├── optipc_v3.py        # Updates, DNS and extra tweaks
├── optipc_v4.py        # Debloat, app installation, restore
├── optipc_v5.py        # Interface
├── optipc_v6.py        # Themes, startup and storage
├── optipc_v7.py        # Entry point: icons, gradients, app categories
├── Creer_setup.bat     # Builds the executable and installer
├── installer.iss       # Inno Setup script
└── README.md
```

---

## 🎯 Future Improvements

- English interface and language selection
- Merge the versioned files into clear modules
- Full undo for one-click actions
- Automatic update checks
- Digitally signed installer
- Activity log

---

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

Feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is released under the MIT License. See the `LICENSE` file.
