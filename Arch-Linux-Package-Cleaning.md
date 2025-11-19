# 🧹 Arch Linux Package Cleaning Guide

Complete beginner-friendly guide to cleaning packages on Arch Linux, including cache cleaning, orphan removal, and package maintenance.

---

## 📋 Table of Contents

1. [Package Cache](#package-cache)
2. [Orphan Packages](#orphan-packages)
3. [Unused Packages](#unused-packages)
4. [Package Maintenance](#package-maintenance)

---

## 📦 Package Cache

### Clean Cache

**Clean package cache:**

```bash
# Check cache size
du -sh /var/cache/pacman/pkg

# Remove old packages
sudo pacman -Sc

# Remove all cached packages
sudo pacman -Scc
```

### Automatic Cleaning

**Setup auto-clean:**

```bash
# Create hook
sudo vim /etc/pacman.d/hooks/clean-cache.hook
```

**Add:**

```ini
[Trigger]
Operation = Upgrade
Type = Package
Target = *

[Action]
Description = Cleaning package cache...
When = PostTransaction
Exec = /usr/bin/pacman -Sc --noconfirm
```

---

## 🗑️ Orphan Packages

### Find Orphans

**List orphans:**

```bash
# List orphan packages
pacman -Qdt

# List with details
pacman -Qdtt
```

### Remove Orphans

**Remove orphans:**

```bash
# Remove orphans
sudo pacman -Rns $(pacman -Qdtq)

# Interactive removal
sudo pacman -Rns $(pacman -Qdtq) --noconfirm
```

---

## 📋 Unused Packages

### Find Unused

**List unused:**

```bash
# List explicitly installed
pacman -Qe

# List as dependencies
pacman -Qd
```

### Remove Unused

**Remove unused:**

```bash
# Review before removing
pacman -Qdt

# Remove if sure
sudo pacman -Rns package-name
```

---

## 🔧 Package Maintenance

### Update System

**Regular updates:**

```bash
# Update system
sudo pacman -Syu

# Check for updates
pacman -Qu
```

### Verify Packages

**Check packages:**

```bash
# Verify all packages
sudo pacman -Qkk

# Verify specific package
pacman -Qkk package-name
```

---

## 📝 Summary

This guide covered package cache cleaning, orphan removal, unused packages, and package maintenance.

---

## 🔗 Next Steps

- **[Arch Linux Package Management](Arch-Linux-Package-Management)** - Package management
- **[Arch Linux System Maintenance](Arch-Linux-System-Maintenance)** - Maintenance
- **ArchWiki Package Cleaning**: https://wiki.archlinux.org/title/Pacman#Cleaning_the_package_cache

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

