# ✂️ Linux csplit Guide

Complete beginner-friendly guide to csplit on Linux, covering Arch Linux, CachyOS, and other distributions including context-based splitting, pattern-based file splitting, and conditional file division.

---

## 📋 Table of Contents

1. [csplit Basics](#csplit-basics)
2. [Pattern-Based Splitting](#pattern-based-splitting)
3. [Line Number Splitting](#line-number-splitting)
4. [Regular Expression Splitting](#regular-expression-splitting)
5. [Troubleshooting](#troubleshooting)

---

## ✂️ csplit Basics

### Split by Pattern

**Basic usage:**

```bash
# Split by pattern
csplit file.txt /pattern/

# Splits at lines matching pattern
```

### Custom Prefix

**Custom output:**

```bash
# Custom prefix
csplit -f output_ file.txt /pattern/

# -f = prefix (output_xx, output_xy, etc.)
```

---

## 🔍 Pattern-Based Splitting

### Split at Pattern

**Pattern match:**

```bash
# Split at pattern
csplit file.txt /^Chapter/

# Splits at lines starting with "Chapter"
```

### Multiple Patterns

**Multiple splits:**

```bash
# Multiple patterns
csplit file.txt /pattern1/ /pattern2/

# Splits at both patterns
```

---

## 📊 Line Number Splitting

### Split at Line

**Line number:**

```bash
# Split at line number
csplit file.txt 100

# Splits at line 100
```

### Multiple Lines

**Multiple splits:**

```bash
# Multiple line numbers
csplit file.txt 50 100 150

# Splits at lines 50, 100, 150
```

---

## 🎯 Regular Expression Splitting

### Regex Pattern

**Regular expression:**

```bash
# Regex pattern
csplit file.txt '/^Section [0-9]/'

# Splits at lines matching regex
```

### Keep Pattern

**Include pattern:**

```bash
# Keep pattern in output
csplit -k file.txt /pattern/

# -k = keep (keeps files even if pattern not found)
```

---

## 🔧 Troubleshooting

### csplit Not Found

**Check installation:**

```bash
# csplit is part of coreutils
# Usually pre-installed

# Check csplit
which csplit
```

---

## 📝 Summary

This guide covered csplit usage, pattern-based splitting, and context-based file division for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[split Guide](Linux-split-Guide)** - Size-based splitting
- **[sed Guide](Linux-sed-awk-Guide)** - Text processing
- **[grep Guide](Grep-Command-Guide)** - Pattern matching
- **csplit Documentation**: `man csplit`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

