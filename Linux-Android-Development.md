# 📱 Linux Android Development Guide

Complete beginner-friendly guide to Android development on Linux, covering Arch Linux, CachyOS, and other distributions including Android Studio, ADB, and app development.

---

## 📋 Table of Contents

1. [Android Studio Installation](#android-studio-installation)
2. [ADB Setup](#adb-setup)
3. [Android Development](#android-development)
4. [Troubleshooting](#troubleshooting)

---

## 📦 Android Studio Installation

### Install Android Studio

**Arch/CachyOS:**

```bash
# Install Android Studio
yay -S android-studio

# Or download from developer.android.com
```

**Debian/Ubuntu:**

```bash
# Download from developer.android.com
# Or use snap
sudo snap install android-studio --classic
```

**Fedora:**

```bash
# Download from developer.android.com
```

### Launch Android Studio

**Start Android Studio:**

```bash
# Launch
android-studio

# Or from application menu
```

---

## 🔌 ADB Setup

### Install ADB

**Arch/CachyOS:**

```bash
# Install ADB
sudo pacman -S android-tools

# Verify
adb version
```

**Debian/Ubuntu:**

```bash
sudo apt install adb
```

**Fedora:**

```bash
sudo dnf install android-tools
```

### Connect Device

**Connect Android device:**

```bash
# Enable USB debugging on device
# Connect via USB
adb devices

# Should show device
```

---

## 📱 Android Development

### Create Project

**New project:**

1. **Android Studio** → **New Project**
2. **Select** template
3. **Configure** project
4. **Start** coding

### Build APK

**Build application:**

1. **Build** → **Build Bundle(s) / APK(s)**
2. **Select** APK
3. **Wait** for build
4. **Locate** APK file

---

## 🔧 Troubleshooting

### ADB Not Detecting Device

**Fix permissions:**

```bash
# Add udev rules
sudo vim /etc/udev/rules.d/51-android.rules
```

**Add:**

```
SUBSYSTEM=="usb", ATTR{idVendor}=="####", MODE="0666"
```

---

## 📝 Summary

This guide covered Android development setup for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Development Environment](Linux-Development-Environment)** - Development setup
- **[VS Code Guide](Linux-VS-Code-Guide)** - VS Code setup
- **Android Developer**: https://developer.android.com/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

