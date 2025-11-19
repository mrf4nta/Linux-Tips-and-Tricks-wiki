# 🎨 Arch Linux Color Management Guide

Complete beginner-friendly guide to color management on Arch Linux, including color profiles, display calibration, and color accuracy.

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
# Install color management
sudo pacman -S colord

# Enable service
sudo systemctl enable colord
sudo systemctl start colord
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
# Install DisplayCAL
yay -S displaycal

# Launch
displaycal
```

### ArgyllCMS

**Install ArgyllCMS:**

```bash
# Install ArgyllCMS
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

### GNOME Color

**GNOME color:**

```bash
# Install GNOME color
sudo pacman -S gnome-color-manager

# Launch
gnome-color-manager
```

---

## 🔧 Troubleshooting

### Profile Not Applied

**Check profile:**

```bash
# Check active profile
colormgr get-devices-by-kind display

# Set profile
colormgr device-add-profile device-id profile-id
```

---

## 📝 Summary

This guide covered color profiles, display calibration, color tools, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Graphics Drivers](Arch-Linux-Graphics-Drivers)** - GPU setup
- **[Arch Linux Multiple Monitors](Arch-Linux-Multiple-Monitors)** - Multi-monitor
- **ArchWiki Color Management**: https://wiki.archlinux.org/title/Color_management

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

