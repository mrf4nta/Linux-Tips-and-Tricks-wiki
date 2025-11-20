# 📄 Linux fold Guide

Complete beginner-friendly guide to fold on Linux, covering Arch Linux, CachyOS, and other distributions including line wrapping, text folding, and width limiting.

---

## 📋 Table of Contents

1. [fold Basics](#fold-basics)
2. [Line Wrapping](#line-wrapping)
3. [Width Control](#width-control)
4. [Byte vs Character](#byte-vs-character)
5. [Troubleshooting](#troubleshooting)

---

## 📄 fold Basics

### Wrap Lines

**Basic usage:**

```bash
# Wrap lines
fold file.txt

# Wraps to default width (80)
```

### Custom Width

**Set width:**

```bash
# Custom width
fold -w 60 file.txt

# -w = width (60 characters)
```

---

## 📏 Line Wrapping

### Default Width

**80 characters:**

```bash
# Default width (80)
fold file.txt

# Wraps to 80 characters
```

### Narrow Lines

**Narrow wrap:**

```bash
# Narrow wrap
fold -w 40 file.txt

# 40 characters per line
```

---

## 📐 Width Control

### Wide Lines

**Wide wrap:**

```bash
# Wide wrap
fold -w 120 file.txt

# 120 characters per line
```

### No Limit

**No wrapping:**

```bash
# No wrapping (very wide)
fold -w 1000 file.txt

# Very wide lines
```

---

## 🔤 Byte vs Character

### Byte Count

**Count bytes:**

```bash
# Byte count (default)
fold -b -w 80 file.txt

# -b = bytes (counts bytes, not characters)
```

### Character Count

**Count characters:**

```bash
# Character count (default)
fold -w 80 file.txt

# Counts characters (handles UTF-8)
```

---

## 🔧 Troubleshooting

### fold Not Found

**Check installation:**

```bash
# fold is part of coreutils
# Usually pre-installed

# Check fold
which fold
```

---

## 📝 Summary

This guide covered fold usage, line wrapping, and text folding for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[fmt Guide](Linux-fmt-Guide)** - Text formatting
- **[Text Processing](Linux-Text-Processing)** - Text manipulation
- **[sed Guide](Linux-sed-awk-Guide)** - Text processing
- **fold Documentation**: `man fold`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

