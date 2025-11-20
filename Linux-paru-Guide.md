# 📦 Linux paru Guide

Complete beginner-friendly guide to paru AUR helper on Linux, covering Arch Linux, CachyOS, and other distributions including installation, usage, and AUR package management.

---

## 📋 Table of Contents

1. [paru Installation](#paru-installation)
2. [paru Basics](#paru-basics)
3. [AUR Packages](#aur-packages)
4. [paru Configuration](#paru-configuration)
5. [Troubleshooting](#troubleshooting)

---

## 📦 paru Installation

### Install paru

**Arch/CachyOS:**

```bash
# Install git and base-devel
sudo pacman -S git base-devel

# Clone paru
git clone https://aur.archlinux.org/paru.git
cd paru

# Build and install
makepkg -si
```

### Verify Installation

**Check paru:**

```bash
# Check version
paru --version

# Check help
paru --help
```

---

## 🔧 paru Basics

### Search Packages

**Search AUR:**

```bash
# Search packages
paru package-name

# Search with details
paru -Ss package-name
```

### Install Packages

**Install from AUR:**

```bash
# Install package
paru -S package-name

# Install with confirmation
paru -S package-name --noconfirm
```

---

## 📥 AUR Packages

### Update Packages

**Update system:**

```bash
# Update all packages
paru -Syu

# Update AUR packages only
paru -Sua
```

### Remove Packages

**Uninstall:**

```bash
# Remove package
paru -R package-name

# Remove with dependencies
paru -Rs package-name
```

---

## ⚙️ paru Configuration

### Configuration File

**Edit config:**

```bash
# Edit config
vim ~/.config/paru/paru.conf
```

### Common Settings

**Configuration:**

```
# AUR URL
AURURL=https://aur.archlinux.org

# Build directory
BUILDDIR=$HOME/.cache/paru

# Editor
EDITOR=vim
```

---

## 🔧 Troubleshooting

### paru Not Working

**Check installation:**

```bash
# Check paru
which paru
paru --version

# Reinstall if needed
cd ~/paru
makepkg -si
```

---

## 📝 Summary

This guide covered paru installation, AUR package management, and configuration for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[yay Guide](Linux-yay-Guide)** - yay AUR helper
- **[Package Management](Linux-Package-Management)** - Package management
- **paru**: https://github.com/Morganamilo/paru

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

