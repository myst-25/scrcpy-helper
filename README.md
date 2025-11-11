# 📱 SCRCPY Helper

A **Windows helper project** for [scrcpy](https://github.com/Genymobile/scrcpy) that makes it super easy to launch Android screen mirroring sessions automatically — even when you have multiple devices connected.

---

## 🚀 Overview

**SCRCPY Helper** includes two Windows batch scripts:

1. 🧠 **Smart SCRCPY Launcher** – automatically detects connected ADB devices and launches scrcpy:
   - 0 devices → exits immediately  
   - 1 device → launches one scrcpy window  
   - 2+ devices → launches the first two devices automatically  
   - Handles disconnections gracefully  
   - Can apply per-device settings (e.g., a “conservative” mode for unstable devices)

2. ⚡ **Simple High-Quality Launcher** – quickly starts one scrcpy session with high-quality settings.

---

## 📦 Download

You can download both script files directly from the GitHub repository:

🔗 **GitHub Project:** [SCRCPY Helper](https://github.com/yourusername/scrcpy-helper)

| File | Description | Download Link |
|------|--------------|----------------|
| `smart-scrcpy-launcher.txt` | Smart launcher for 0–2+ devices with auto-detection | [Download](https://github.com/yourusername/scrcpy-helper/blob/main/smart-scrcpy-launcher.txt) |
| `simple-high-quality-scrcpy.txt` | Simple single-device launcher with high-quality options | [Download](https://github.com/yourusername/scrcpy-helper/blob/main/simple-high-quality-scrcpy.txt) |

> 💡 **Note:** After downloading, rename the files to `.bat` (e.g., `smart-scrcpy-launcher.bat`) before running.

---

## 🧰 Requirements

- Windows 10 or 11  
- [Android Platform Tools (ADB)](https://developer.android.com/studio/releases/platform-tools)  
- [scrcpy](https://github.com/Genymobile/scrcpy)  
- USB debugging enabled on your Android device(s)

Make sure both `adb.exe` and `scrcpy.exe` are in your **PATH**, or place them in the same folder as the `.bat` scripts.

---

## ⚙️ Usage

### Option 1: Smart Launcher

Launch the multi-device aware script:
```cmd
smart-scrcpy-launcher.bat

# Project Title

A brief description of what this project does and who it's for

