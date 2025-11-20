# 🔄 Linux rev Guide

Complete beginner-friendly guide to rev on Linux, covering Arch Linux, CachyOS, and other distributions including reversing characters, line reversal, and character order reversal.

---

## 📋 Table of Contents

1. [rev Basics](#rev-basics)
2. [Character Reversal](#character-reversal)
3. [Line Reversal](#line-reversal)
4. [File Processing](#file-processing)
5. [Troubleshooting](#troubleshooting)

---

## 🔄 rev Basics

### Reverse Characters

**Basic usage:**

```bash
# Reverse characters
rev file.txt

# Reverses characters in each line
```

### From Input

**Pipe input:**

```bash
# Reverse from input
echo "Hello" | rev

# Output: olleH
```

---

## 🔤 Character Reversal

### Line by Line

**Per line:**

```bash
# Reverse each line
rev file.txt

# Reverses characters in each line
```

### Example

**Example output:**

```bash
# Input: "Hello World"
# Output: "dlroW olleH"
```

---

## 📄 Line Reversal

### All Lines

**All lines:**

```bash
# Reverse all lines
rev file.txt

# Reverses characters in every line
```

### Specific Lines

**Filter lines:**

```bash
# Specific lines
head -5 file.txt | rev

# Reverses first 5 lines
```

---

## 📁 File Processing

### Multiple Files

**Multiple files:**

```bash
# Multiple files
rev file1.txt file2.txt

# Reverses each file
```

### Save Output

**Save to file:**

```bash
# Save output
rev file.txt > reversed.txt

# Saves reversed output
```

---

## 🔧 Troubleshooting

### rev Not Found

**Check installation:**

```bash
# rev is part of util-linux
# Usually pre-installed

# Check rev
which rev
```

---

## 📝 Summary

This guide covered rev usage, character reversal, and line reversal for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[tac Guide](Linux-tac-Guide)** - Reverse line order
- **[cat Guide](Linux-cat-Guide)** - Display files
- **[Text Processing](Linux-Text-Processing)** - Text manipulation
- **rev Documentation**: `man rev`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

