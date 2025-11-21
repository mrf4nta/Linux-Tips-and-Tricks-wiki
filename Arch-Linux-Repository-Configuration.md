# 📦 Arch Linux Repository Configuration Guide

Complete beginner-friendly guide to configuring package repositories on Arch Linux, including mirror selection, repository priorities, and repository management.

---

## 📋 Table of Contents

1. [Understanding Repositories](#understanding-repositories)
2. [Mirror Configuration](#mirror-configuration)
3. [Repository Priorities](#repository-priorities)
4. [Custom Repositories](#custom-repositories)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Repositories

### Official Repositories

**Main repositories:**

- **core**: Core packages
- **extra**: Extra packages
- **community**: Community packages
- **multilib**: 32-bit packages

### Repository Configuration

**Edit pacman.conf:**

```bash
# Edit config
sudo vim /etc/pacman.conf
```

---

## 🌍 Mirror Configuration

### Using Reflector

**Generate mirrors:**

```bash
# Install reflector
sudo pacman -S reflector

# Generate top 10 mirrors
sudo reflector --country "United States" --latest 10 --sort rate --save /etc/pacman.d/mirrorlist

# Update
sudo reflector --latest 20 --sort rate --save /etc/pacman.d/mirrorlist
```

### Manual Mirror Selection

**Edit mirrorlist:**

```bash
# Edit mirrorlist
sudo vim /etc/pacman.d/mirrorlist

# Uncomment preferred mirrors
# Order matters - first is tried first
```

---

## ⚡ Repository Priorities

### Priority Configuration

**Set priorities:**

```bash
# Edit pacman.conf
sudo vim /etc/pacman.conf
```

**Example:**

```
[core]
Include = /etc/pacman.d/mirrorlist

[extra]
Include = /etc/pacman.d/mirrorlist

[community]
Include = /etc/pacman.d/mirrorlist
```

---

## 🔧 Custom Repositories

### Add Custom Repository

**Add repository:**

```bash
# Edit pacman.conf
sudo vim /etc/pacman.conf
```

**Add:**

```
[custom]
Server = https://example.com/repo/$arch
```

**Update:**

```bash
# Update database (use -Syu for full update)
sudo pacman -Syu

# Note: -Sy without -u can cause dependency issues
# Only use -Sy when specifically checking package availability
```

---

## 🔧 Troubleshooting

### Slow Downloads

**Change mirror:**

```bash
# Use reflector
sudo reflector --country "United States" --latest 10 --sort rate --save /etc/pacman.d/mirrorlist

# Update
sudo pacman -Syu
```

### Repository Errors

**Fix errors:**

```bash
# Update package database and upgrade (recommended)
# Note: Always use -Syu together to avoid dependency issues
sudo pacman -Syu

# Clear cache
sudo pacman -Sc
```

---

## 📝 Summary

This guide covered repository configuration, mirrors, priorities, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Package Management](Arch-Linux-Package-Management)** - Package management
- **[Arch Linux System Configuration](Arch-Linux-System-Configuration)** - System setup
- **ArchWiki Pacman**: https://wiki.archlinux.org/title/Pacman

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

