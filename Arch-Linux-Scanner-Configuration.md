# 📷 Arch Linux Scanner Configuration Guide

Complete beginner-friendly guide to scanner configuration on Arch Linux, including SANE setup, scanner drivers, and scanning applications.

---

## 📋 Table of Contents

1. [Installing SANE](#installing-sane)
2. [Scanner Drivers](#scanner-drivers)
3. [Scanning Applications](#scanning-applications)
4. [Troubleshooting](#troubleshooting)

---

## 🔧 Installing SANE

### Install SANE

**Install packages:**

```bash
# Install SANE
sudo pacman -S sane

# Install frontend
sudo pacman -S sane-airscan
```

### Test Scanner

**Detect scanner:**

```bash
# List scanners
scanimage -L

# Test scan
scanimage > test.pnm
```

---

## 📦 Scanner Drivers

### Install Drivers

**Install drivers:**

```bash
# Install drivers
sudo pacman -S sane-airscan

# For specific scanners
# Check: https://wiki.archlinux.org/title/SANE
```

### Configure Scanner

**Edit config:**

```bash
# Edit SANE config
sudo vim /etc/sane.d/dll.conf
```

---

## 📱 Scanning Applications

### Simple Scan

**Install Simple Scan:**

```bash
# Install Simple Scan
sudo pacman -S simple-scan

# Launch
simple-scan
```

### XSane

**Install XSane:**

```bash
# Install XSane
sudo pacman -S xsane

# Launch
xsane
```

### gscan2pdf

**Install gscan2pdf:**

```bash
# Install gscan2pdf
sudo pacman -S gscan2pdf

# Launch
gscan2pdf
```

---

## 🔧 Troubleshooting

### Scanner Not Detected

**Check connection:**

```bash
# List USB devices
lsusb | grep -i scanner

# Check SANE
scanimage -L

# Check permissions
ls -l /dev/bus/usb/
```

### Permission Issues

**Fix permissions:**

```bash
# Add user to scanner group
sudo usermod -aG scanner username

# Log out and back in
```

---

## 📝 Summary

This guide covered SANE installation, scanner drivers, scanning applications, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Printer Configuration](Arch-Linux-Printer-Configuration)** - Printers
- **[Arch Linux Hardware Detection](Arch-Linux-Hardware-Detection)** - Hardware
- **ArchWiki SANE**: https://wiki.archlinux.org/title/SANE

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

