# 🔐 Linux umask Guide

Complete beginner-friendly guide to umask on Linux, covering Arch Linux, CachyOS, and other distributions including file permission masks, default permissions, and permission control.

---

## 📋 Table of Contents

1. [umask Basics](#umask-basics)
2. [Viewing umask](#viewing-umask)
3. [Setting umask](#setting-umask)
4. [Permission Calculation](#permission-calculation)
5. [Troubleshooting](#troubleshooting)

---

## 🔐 umask Basics

### View umask

**Basic usage:**

```bash
# View current umask
umask

# Shows current umask value
```

### Symbolic Format

**Symbolic output:**

```bash
# Symbolic format
umask -S

# -S = symbolic (human-readable)
```

---

## 👀 Viewing umask

### Current Value

**Current umask:**

```bash
# Current umask
umask

# Output: 0022 (octal)
```

### Symbolic Display

**Human-readable:**

```bash
# Symbolic display
umask -S

# Output: u=rwx,g=rx,o=rx
```

---

## ⚙️ Setting umask

### Set umask

**Change umask:**

```bash
# Set umask
umask 022

# Sets umask to 022
```

### Symbolic umask

**Symbolic format:**

```bash
# Symbolic umask
umask u=rwx,g=rx,o=

# Sets permissions via symbolic format
```

---

## 🧮 Permission Calculation

### How umask Works

**Calculation:**

```bash
# Default file: 666 (rw-rw-rw-)
# umask: 022 (----w--w-)
# Result: 644 (rw-r--r--)

# Default directory: 777 (rwxrwxrwx)
# umask: 022 (----w--w-)
# Result: 755 (rwxr-xr-x)
```

### Common umask Values

**Common values:**

```bash
# 022 = rw-r--r-- (files), rwxr-xr-x (dirs)
umask 022

# 002 = rw-rw-r-- (files), rwxrwxr-x (dirs)
umask 002

# 077 = rw------- (files), rwx------ (dirs)
umask 077
```

---

## 🔧 Troubleshooting

### umask Not Found

**Check installation:**

```bash
# umask is built-in shell command
# Always available in bash

# Check bash
which bash
```

---

## 📝 Summary

This guide covered umask usage, file permission masks, and default permissions for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[chmod Guide](Linux-chmod-chown-Guide)** - Change permissions
- **[File Permissions](Linux-File-Permissions)** - Permission guide
- **[User and Groups](Linux-User-Groups)** - User management
- **umask Documentation**: `man bash` (built-in)

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

