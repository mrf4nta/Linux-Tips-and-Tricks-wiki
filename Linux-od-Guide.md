# 🔍 Linux od Guide

Complete beginner-friendly guide to od on Linux, covering Arch Linux, CachyOS, and other distributions including octal dump, file inspection, and binary data analysis.

---

## 📋 Table of Contents

1. [od Basics](#od-basics)
2. [Octal Dump](#octal-dump)
3. [Different Formats](#different-formats)
4. [File Inspection](#file-inspection)
5. [Troubleshooting](#troubleshooting)

---

## 🔍 od Basics

### Octal Dump

**Basic usage:**

```bash
# Octal dump
od file.txt

# Shows file in octal format
```

### Hexadecimal

**Hex format:**

```bash
# Hexadecimal format
od -x file.txt

# -x = hexadecimal (shows in hex)
```

---

## 📊 Octal Dump

### Default Format

**Octal output:**

```bash
# Default octal format
od file.txt

# Shows:
# - Offset (octal)
# - Octal bytes
# - ASCII representation
```

### Address Format

**Address display:**

```bash
# Address in decimal
od -A d file.txt

# -A = address (d = decimal)
```

---

## 🔢 Different Formats

### Hexadecimal

**Hex dump:**

```bash
# Hexadecimal dump
od -x file.txt

# Shows in hexadecimal
```

### Decimal

**Decimal format:**

```bash
# Decimal format
od -d file.txt

# -d = decimal (shows in decimal)
```

---

## 📄 File Inspection

### ASCII View

**ASCII representation:**

```bash
# ASCII view
od -c file.txt

# -c = characters (shows ASCII)
```

### String View

**String format:**

```bash
# String format
od -S file.txt

# -S = strings (shows strings)
```

---

## 🔧 Troubleshooting

### od Not Found

**Check installation:**

```bash
# od is part of coreutils
# Usually pre-installed

# Check od
which od
```

---

## 📝 Summary

This guide covered od usage, octal dump, and binary data analysis for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[hexdump Guide](Linux-hexdump-Guide)** - Hex dump alternative
- **[file Guide](Linux-file-Guide)** - File type detection
- **[stat Guide](Linux-stat-Guide)** - File statistics
- **od Documentation**: `man od`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

