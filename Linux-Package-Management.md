# 📦 Linux Package Management Guide

Complete beginner-friendly guide to package management on Linux, covering Arch Linux, CachyOS, and other distributions using pacman, AUR helpers, and package repositories.

---

## 📋 Table of Contents

1. [Understanding Package Management](#understanding-package-management)
2. [Pacman Basics (Arch/CachyOS)](#pacman-basics-archcachyos)
3. [Installing Packages](#installing-packages)
4. [Removing Packages](#removing-packages)
5. [Updating System](#updating-system)
6. [Searching Packages](#searching-packages)
7. [Arch User Repository (AUR)](#arch-user-repository-aur)
8. [AUR Helpers](#aur-helpers)
9. [Other Distribution Package Managers](#other-distribution-package-managers)
10. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Package Management

### What is Package Management?

**Package management** is the process of installing, updating, and removing software on your system.

**What is a package?**
- **Package**: A compressed archive containing software and its files
- **Contains**: Program files, configuration files, documentation, dependencies
- **Purpose**: Makes installing software easy and organized

**Why package management matters:**
- **Easy installation**: Install software with one command
- **Dependency handling**: Automatically installs required libraries
- **Updates**: Easy to update all software at once
- **Removal**: Cleanly removes software and its files
- **Security**: Packages are verified and signed

---

## 🔧 Pacman Basics (Arch/CachyOS)

### What is Pacman?

**pacman** (Package Manager) is the official package manager for Arch Linux, CachyOS, and other Arch-based distributions.

**What it does:**
- Installs, updates, and removes packages
- Manages dependencies automatically
- Syncs with package repositories
- Verifies package integrity

### Basic Syntax

**General format:**

```bash
pacman [options] [package(s)]
```

**Common options:**
- `-S`: Sync (install/update)
- `-R`: Remove
- `-U`: Upgrade (from file)
- `-Q`: Query (local database)
- `-Syu`: Sync, update, upgrade

---

## 📥 Installing Packages

### Install Single Package

**Basic installation:**

```bash
# Install a package
sudo pacman -S package-name

# Example: Install Firefox
sudo pacman -S firefox
```

**What happens:**
1. Downloads package
2. Resolves dependencies
3. Installs package
4. Updates package database

### Install Multiple Packages

**Install several packages:**

```bash
# Install multiple packages
sudo pacman -S package1 package2 package3

# Example
sudo pacman -S firefox vim git
```

### Install from Group

**Install package groups:**

```bash
# List groups
pacman -Sg

# Install group
sudo pacman -S gnome
```

---

## 🗑️ Removing Packages

### Remove Package

**Basic removal:**

```bash
# Remove package
sudo pacman -R package-name

# Remove with dependencies
sudo pacman -Rs package-name

# Remove with config files
sudo pacman -Rns package-name
```

### Remove Orphans

**Remove unused packages:**

```bash
# List orphans
pacman -Qdt

# Remove orphans
sudo pacman -Rns $(pacman -Qdtq)
```

---

## 🔄 Updating System

### Update Package Database

**Refresh package list:**

```bash
# Update database and upgrade (recommended method)
# Note: Always use -Syu together to avoid dependency issues
sudo pacman -Syu
```

**What `-Syu` does:**
- `-S`: Sync (install/update packages)
- `-y`: Refresh package database (download latest package lists)
- `-u`: Upgrade installed packages (update to newer versions)

**Note:** Always use `-Syu` together. Using `-Sy` without `-u` can cause dependency issues.

### Check for Updates

**Check what will be updated:**

```bash
# Check updates
pacman -Qu
```

---

## 🔍 Searching Packages

### Search Repositories

**Search for packages:**

```bash
# Search by name
pacman -Ss package-name

# Example
pacman -Ss firefox
```

### Search Installed

**Search installed packages:**

```bash
# Search installed
pacman -Qs package-name
```

---

## 📚 Arch User Repository (AUR)

### What is AUR?

**AUR** (Arch User Repository) is a community-driven repository for Arch-based distributions.

**Features:**
- Community-maintained packages
- Not in official repositories
- Built from source
- User-contributed

### Installing from AUR

**Manual installation:**

```bash
# Clone AUR package
git clone https://aur.archlinux.org/package-name.git
cd package-name

# Build and install
makepkg -si
```

---

## 🛠️ AUR Helpers

### yay

**Install yay:**

```bash
# Install yay
sudo pacman -S yay

# Or from AUR
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

**Use yay:**

```bash
# Install from AUR
yay -S package-name

# Update AUR packages
yay -Sua

# Update everything
yay -Syu
```

### paru

**Install paru:**

```bash
# Install paru
yay -S paru

# Or from AUR
git clone https://aur.archlinux.org/paru.git
cd paru
makepkg -si
```

**Use paru:**

```bash
# Install from AUR
paru -S package-name

# Update AUR packages
paru -Sua
```

---

## 📦 Other Distribution Package Managers

### Debian/Ubuntu (apt)

**Basic commands:**

```bash
# Update
sudo apt update
sudo apt upgrade

# Install
sudo apt install package-name

# Remove
sudo apt remove package-name
```

### Fedora (dnf)

**Basic commands:**

```bash
# Update
sudo dnf update

# Install
sudo dnf install package-name

# Remove
sudo dnf remove package-name
```

### openSUSE (zypper)

**Basic commands:**

```bash
# Update
sudo zypper update

# Install
sudo zypper install package-name

# Remove
sudo zypper remove package-name
```

---

## 🔧 Troubleshooting

### Package Conflicts

**Resolve conflicts:**

```bash
# Check conflicts
pacman -Qkk

# Force reinstall
sudo pacman -S package-name --overwrite "*"
```

### Broken Dependencies

**Fix dependencies:**

```bash
# Check dependencies
pacman -Dk

# Fix broken packages
sudo pacman -Syu
```

### Cache Issues

**Clear cache:**

```bash
# Check cache size
du -sh /var/cache/pacman/pkg

# Clean cache
sudo pacman -Sc

# Clean all cache
sudo pacman -Scc
```

---

## 📝 Summary

This guide covered package management for Arch Linux, CachyOS, and other distributions, including pacman, AUR, and troubleshooting.

---

## 🔗 Next Steps

- **[Repository Configuration](Linux-Repository-Configuration)** - Repository setup
- **[Package Cleaning](Linux-Package-Cleaning)** - Package maintenance
- **ArchWiki Pacman**: https://wiki.archlinux.org/title/Pacman

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

