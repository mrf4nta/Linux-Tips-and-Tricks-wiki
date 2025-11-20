# 📄 Linux tempfile Guide

Complete beginner-friendly guide to tempfile on Linux, covering Arch Linux, CachyOS, and other distributions including temporary file creation, temp file management, and script utilities.

---

## 📋 Table of Contents

1. [tempfile Installation](#tempfile-installation)
2. [tempfile Basics](#tempfile-basics)
3. [Temporary Files](#temporary-files)
4. [Options](#options)
5. [Troubleshooting](#troubleshooting)

---

## 📦 tempfile Installation

### Install tempfile

**Arch/CachyOS:**

```bash
# Install debianutils (includes tempfile)
sudo pacman -S debianutils
```

**Debian/Ubuntu:**

```bash
# Usually pre-installed
```

**Fedora:**

```bash
sudo dnf install debianutils
```

---

## 📄 tempfile Basics

### Create Temp File

**Basic usage:**

```bash
# Create temporary file
tempfile

# Creates file in /tmp/
# Returns filename
```

### Use in Script

**Assign to variable:**

```bash
# In script
TEMP_FILE=$(tempfile)
echo "Data" > "$TEMP_FILE"
# Use file
rm "$TEMP_FILE"
```

---

## 📁 Temporary Files

### Default Location

**System temp:**

```bash
# Creates in /tmp/
tempfile

# Output: /tmp/fileXXXXXX
```

### Custom Prefix

**Custom prefix:**

```bash
# Custom prefix
tempfile -p myprefix

# -p = prefix (custom prefix)
```

---

## ⚙️ Options

### Suffix

**Custom suffix:**

```bash
# Custom suffix
tempfile -s .txt

# -s = suffix (file extension)
```

### Directory

**Custom directory:**

```bash
# Custom directory
tempfile -d /custom/tmp

# -d = directory (custom location)
```

---

## 🔧 Troubleshooting

### tempfile Not Found

**Check installation:**

```bash
# Check tempfile
which tempfile

# Install if missing
sudo pacman -S debianutils
```

---

## 📝 Summary

This guide covered tempfile usage, temporary file creation, and temp file management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[mktemp Guide](Linux-mktemp-Guide)** - Modern temp file creation
- **[Bash Scripting Guide](Linux-Bash-Scripting-Guide)** - Scripting basics
- **tempfile Documentation**: `man tempfile`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

