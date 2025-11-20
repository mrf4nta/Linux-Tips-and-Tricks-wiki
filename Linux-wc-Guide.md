# 📊 Linux wc Guide

Complete beginner-friendly guide to wc on Linux, covering Arch Linux, CachyOS, and other distributions including counting lines, words, characters, and file statistics.

---

## 📋 Table of Contents

1. [Understanding wc](#understanding-wc)
2. [wc Basics](#wc-basics)
3. [Counting Options](#counting-options)
4. [Practical Examples](#practical-examples)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding wc

### What is wc?

**wc** (word count) counts lines, words, and characters.

**Uses:**
- **Count lines**: Number of lines
- **Count words**: Number of words
- **Count characters**: Number of characters
- **File statistics**: Get file info

**Why it matters:**
- **Text analysis**: Analyze text files
- **Scripts**: Count in scripts
- **File info**: Quick file statistics

---

## 📊 wc Basics

### Count Everything

**Full count:**

```bash
# Count lines, words, characters
wc file.txt

# Output: lines words characters filename
```

### Multiple Files

**Count several:**

```bash
# Count multiple files
wc file1.txt file2.txt

# Shows each file and total
```

---

## 🔢 Counting Options

### Count Lines

**Line count:**

```bash
# Count lines only
wc -l file.txt

# Or
cat file.txt | wc -l
```

### Count Words

**Word count:**

```bash
# Count words only
wc -w file.txt

# Word count
```

### Count Characters

**Character count:**

```bash
# Count characters
wc -c file.txt

# Byte count
```

### Count Bytes

**Byte count:**

```bash
# Count bytes
wc -c file.txt

# Same as characters for ASCII
```

---

## 💡 Practical Examples

### Count Files

**Directory stats:**

```bash
# Count files
ls -1 | wc -l

# Number of files
```

### Count Code Lines

**Code statistics:**

```bash
# Count lines in code
find . -name "*.py" -exec wc -l {} +

# Total lines in Python files
```

---

## 🔧 Troubleshooting

### wc Not Found

**Check installation:**

```bash
# Check wc
which wc

# Usually in coreutils
# Install if missing
sudo pacman -S coreutils
```

---

## 📝 Summary

This guide covered wc usage, counting options, and file statistics for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[sort Guide](Linux-sort-Guide)** - Text sorting
- **[cut Guide](Linux-cut-Guide)** - Field extraction
- **wc Documentation**: `man wc`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

