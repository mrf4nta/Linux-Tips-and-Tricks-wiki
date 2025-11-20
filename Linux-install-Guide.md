# 📦 Linux install Guide

Complete beginner-friendly guide to install on Linux, covering Arch Linux, CachyOS, and other distributions including file installation, copying with permissions, and system file management.

---

## 📋 Table of Contents

1. [install Basics](#install-basics)
2. [File Installation](#file-installation)
3. [Directory Installation](#directory-installation)
4. [Permissions](#permissions)
5. [Troubleshooting](#troubleshooting)

---

## 📦 install Basics

### Copy File

**Basic usage:**

```bash
# Copy file
install file.txt /path/destination/

# Copies file to destination
```

### With Permissions

**Set permissions:**

```bash
# Copy with permissions
install -m 755 script.sh /usr/local/bin/

# -m = mode (sets permissions)
```

---

## 📄 File Installation

### Install File

**Copy file:**

```bash
# Install file
install file.txt /path/destination/

# Copies file
```

### Backup Existing

**Backup:**

```bash
# Backup existing
install -b file.txt /path/destination/

# -b = backup (creates backup)
```

---

## 📂 Directory Installation

### Create Directory

**Make directory:**

```bash
# Create directory
install -d /path/newdir/

# -d = directory (creates directory)
```

### Directory Tree

**Create tree:**

```bash
# Create directory tree
install -d /path/to/tree/

# Creates all parent directories
```

---

## 🔐 Permissions

### Set Mode

**File permissions:**

```bash
# Set permissions
install -m 644 file.txt /path/

# -m = mode (644 = rw-r--r--)
```

### Owner and Group

**Set ownership:**

```bash
# Set owner and group
install -o user -g group file.txt /path/

# -o = owner
# -g = group
```

---

## 🔧 Troubleshooting

### install Not Found

**Check installation:**

```bash
# install is part of coreutils
# Usually pre-installed

# Check install
which install
```

---

## 📝 Summary

This guide covered install usage, file installation, and system file management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[cp Guide](Linux-cp-Guide)** - File copying
- **[chmod Guide](Linux-chmod-chown-Guide)** - Permissions
- **[chown Guide](Linux-chmod-chown-Guide)** - Ownership
- **install Documentation**: `man install`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

