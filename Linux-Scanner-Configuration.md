# 📷 Linux Scanner Configuration Guide

Complete beginner-friendly guide to scanner configuration on Linux, covering Arch Linux, CachyOS, and other distributions including SANE setup, scanner drivers, and scanning applications.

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
# Arch/CachyOS
sudo pacman -S sane

# Install frontend
sudo pacman -S sane-airscan
```

**Debian/Ubuntu:**

```bash
sudo apt install sane sane-utils
```

**Fedora:**

```bash
sudo dnf install sane-backends sane-frontends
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
# Arch/CachyOS
sudo pacman -S simple-scan

# Launch
simple-scan
```

### XSane

**Install XSane:**

```bash
# Arch/CachyOS
sudo pacman -S xsane

# Launch
xsane
```

---

## 🔧 Troubleshooting

### Scanner Not Detected

**Check scanner:**

```bash
# List scanners
scanimage -L

# Check USB
lsusb | grep -i scanner

# Check kernel messages
dmesg | grep -i scanner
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

This guide covered scanner configuration for Arch Linux, CachyOS, and other distributions, including SANE setup, drivers, and scanning applications.

---

## 🔗 Next Steps

- **[Hardware Detection](Linux-Hardware-Detection)** - Hardware setup
- **[Printer Configuration](Linux-Printer-Configuration)** - Printer setup
- **ArchWiki SANE**: https://wiki.archlinux.org/title/SANE

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

