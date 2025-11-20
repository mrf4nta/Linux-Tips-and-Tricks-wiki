# ✂️ Linux split Guide

Complete beginner-friendly guide to split on Linux, covering Arch Linux, CachyOS, and other distributions including file splitting, chunk creation, and large file management.

---

## 📋 Table of Contents

1. [split Basics](#split-basics)
2. [Splitting Files](#splitting-files)
3. [Size-Based Splitting](#size-based-splitting)
4. [Line-Based Splitting](#line-based-splitting)
5. [Troubleshooting](#troubleshooting)

---

## ✂️ split Basics

### Split File

**Basic usage:**

```bash
# Split file
split file.txt

# Creates xaa, xab, xac, etc.
```

### Custom Prefix

**Custom output:**

```bash
# Custom prefix
split file.txt output_

# Creates output_aa, output_ab, etc.
```

---

## 📦 Splitting Files

### Default Size

**1000 lines:**

```bash
# Default: 1000 lines per file
split file.txt

# Creates files with 1000 lines each
```

### Custom Size

**Set size:**

```bash
# Custom size (lines)
split -l 500 file.txt

# -l = lines (500 lines per file)
```

---

## 📏 Size-Based Splitting

### Byte Size

**Split by bytes:**

```bash
# Split by bytes
split -b 1M file.txt

# -b = bytes (1MB per file)
```

### Size Units

**Different units:**

```bash
# Kilobytes
split -b 100K file.txt

# Megabytes
split -b 10M file.txt

# Gigabytes
split -b 1G file.txt
```

---

## 📄 Line-Based Splitting

### Lines per File

**Line count:**

```bash
# Lines per file
split -l 1000 file.txt

# -l = lines (1000 lines per file)
```

### Number of Files

**Split into files:**

```bash
# Number of files
split -n 5 file.txt

# -n = number (splits into 5 files)
```

---

## 🔧 Troubleshooting

### split Not Found

**Check installation:**

```bash
# split is part of coreutils
# Usually pre-installed

# Check split
which split
```

---

## 📝 Summary

This guide covered split usage, file splitting, and chunk creation for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[cat Guide](Linux-cat-Guide)** - Combine files
- **[File Operations](Linux-File-Operations)** - File management
- **split Documentation**: `man split`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*
