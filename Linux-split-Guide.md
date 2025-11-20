# ✂️ Linux split Guide

Complete beginner-friendly guide to split on Linux, covering Arch Linux, CachyOS, and other distributions including splitting files, creating chunks, and file division.

---

## 📋 Table of Contents

1. [Understanding split](#understanding-split)
2. [split Basics](#split-basics)
3. [Splitting Files](#splitting-files)
4. [Chunk Options](#chunk-options)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding split

### What is split?

**split** splits files into pieces.

**Uses:**
- **Split files**: Divide large files
- **Create chunks**: Make file chunks
- **File management**: Manage large files
- **Transfer preparation**: Prepare for transfer

**Why it matters:**
- **Large files**: Handle big files
- **File transfer**: Split for transfer
- **File management**: Organize files

---

## ✂️ split Basics

### Split File

**Basic usage:**

```bash
# Split file
split file.txt

# Creates: xaa, xab, xac, etc.
```

### Custom Prefix

**Set prefix:**

```bash
# Custom prefix
split file.txt output_

# Creates: output_aa, output_ab, etc.
```

---

## 📄 Splitting Files

### By Size

**Split by size:**

```bash
# Split by size (1MB chunks)
split -b 1M largefile.txt

# -b = bytes
```

### By Lines

**Split by lines:**

```bash
# Split by lines (1000 lines)
split -l 1000 file.txt

# -l = lines
```

---

## 🔢 Chunk Options

### Numeric Suffixes

**Use numbers:**

```bash
# Numeric suffixes
split -d file.txt output_

# -d = numeric (output_00, output_01)
```

### Custom Suffix Length

**Suffix length:**

```bash
# Custom suffix length
split -a 3 file.txt output_

# -a = suffix length (3 chars)
```

---

## 🔧 Troubleshooting

### split Not Found

**Check installation:**

```bash
# Check split
which split

# Usually in coreutils
# Install if missing
sudo pacman -S coreutils
```

---

## 📝 Summary

This guide covered split usage, file splitting, and chunk creation for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[cat Guide](Linux-cat-Guide)** - Combine files
- **[tar Guide](Linux-tar-Guide)** - Archives
- **split Documentation**: `man split`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

