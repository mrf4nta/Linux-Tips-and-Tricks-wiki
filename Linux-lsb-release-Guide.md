# 📋 Linux lsb-release Guide

Complete beginner-friendly guide to lsb-release on Linux, covering Arch Linux, CachyOS, and other distributions including distribution information, release details, and system identification.

---

## 📋 Table of Contents

1. [lsb-release Installation](#lsb-release-installation)
2. [lsb-release Basics](#lsb-release-basics)
3. [Distribution Information](#distribution-information)
4. [Release Details](#release-details)
5. [Troubleshooting](#troubleshooting)

---

## 📦 lsb-release Installation

### Install lsb-release

**Arch/CachyOS:**

```bash
# Install lsb-release
sudo pacman -S lsb-release
```

**Debian/Ubuntu:**

```bash
sudo apt install lsb-release
```

**Fedora:**

```bash
sudo dnf install redhat-lsb-core
```

---

## 📋 lsb-release Basics

### Distribution Information

**Basic usage:**

```bash
# Show distribution information
lsb_release -a

# -a = all (shows all information)
```

### Short Description

**Brief info:**

```bash
# Short description
lsb_release -d

# -d = description (distribution description)
```

---

## 📊 Distribution Information

### Distribution ID

**Distro name:**

```bash
# Distribution ID
lsb_release -i

# -i = id (distribution identifier)
```

### Release Number

**Version:**

```bash
# Release number
lsb_release -r

# -r = release (release number)
```

---

## 🔍 Release Details

### Codename

**Release codename:**

```bash
# Codename
lsb_release -c

# -c = codename (release codename)
```

### All Information

**Complete details:**

```bash
# All information
lsb_release -a

# Shows:
# - Distributor ID
# - Description
# - Release
# - Codename
```

---

## 🔧 Troubleshooting

### lsb-release Not Found

**Check installation:**

```bash
# Check lsb-release
which lsb_release

# Install if missing
sudo pacman -S lsb-release
```

---

## 📝 Summary

This guide covered lsb-release usage, distribution information, and release details for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[uname Guide](Linux-uname-Guide)** - System information
- **[System Configuration](Linux-System-Configuration)** - System setup
- **lsb-release Documentation**: `man lsb_release`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

