# 🎨 Linux Color Management Guide

Complete beginner-friendly guide to color management on Linux, covering Arch Linux, CachyOS, and other distributions including color profiles, display calibration, and color accuracy.

---

## 📋 Table of Contents

1. [Color Profiles](#color-profiles)
2. [Display Calibration](#display-calibration)
3. [Color Management Tools](#color-management-tools)
4. [Troubleshooting](#troubleshooting)

---

## 🎨 Color Profiles

### Install Color Management

**Install tools:**

```bash
# Arch/CachyOS
sudo pacman -S colord

# Enable and start service (recommended method)
sudo systemctl enable --now colord
```

**Debian/Ubuntu:**

```bash
sudo apt install colord
```

**Fedora:**

```bash
sudo dnf install colord
```

### Install Profiles

**Install ICC profiles:**

```bash
# Install profiles
sudo pacman -S icc-profiles

# Or download from manufacturer
# Place in: /usr/share/color/icc/
```

---

## 🖥️ Display Calibration

### DisplayCAL

**Install DisplayCAL:**

```bash
# Arch/CachyOS
yay -S displaycal

# Launch
displaycal
```

### ArgyllCMS

**Install ArgyllCMS:**

```bash
# Arch/CachyOS
sudo pacman -S argyllcms

# Calibrate
dispcal -v -y l -d 1
```

---

## 🛠️ Color Management Tools

### colord

**Use colord:**

```bash
# List devices
colormgr get-devices

# List profiles
colormgr get-profiles
```

---

## 🔧 Troubleshooting

### Profile Not Applied

**Check profile:**

```bash
# Check devices
colormgr get-devices

# Check profiles
colormgr get-profiles
```

---

## 📝 Summary

This guide covered color management for Arch Linux, CachyOS, and other distributions, including color profiles, display calibration, and color management tools.

---

## 🔗 Next Steps

- **[Hardware Detection](Linux-Hardware-Detection)** - Hardware setup
- **[Display Server Configuration](Linux-Display-Server-Configuration)** - Display servers
- **ArchWiki Color Management**: https://wiki.archlinux.org/title/ICC_profiles

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

