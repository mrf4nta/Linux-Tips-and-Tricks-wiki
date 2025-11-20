# 🔄 Linux tac Guide

Complete beginner-friendly guide to tac on Linux, covering Arch Linux, CachyOS, and other distributions including reversing file output, line reversal, and reverse file display.

---

## 📋 Table of Contents

1. [tac Basics](#tac-basics)
2. [Reversing Files](#reversing-files)
3. [Separator Control](#separator-control)
4. [Multiple Files](#multiple-files)
5. [Troubleshooting](#troubleshooting)

---

## 🔄 tac Basics

### Reverse File

**Basic usage:**

```bash
# Reverse file
tac file.txt

# Displays file in reverse order
```

### From Input

**Pipe input:**

```bash
# Reverse from input
cat file.txt | tac

# Reverses piped input
```

---

## 📄 Reversing Files

### Line Reversal

**Reverse lines:**

```bash
# Reverse lines
tac file.txt

# Last line first, first line last
```

### Multiple Files

**Reverse multiple:**

```bash
# Multiple files
tac file1.txt file2.txt

# Reverses each file
```

---

## 🔀 Separator Control

### Custom Separator

**Set separator:**

```bash
# Custom separator
tac -s "---" file.txt

# -s = separator (splits on "---")
```

### Regex Separator

**Regex pattern:**

```bash
# Regex separator
tac -r -s "^Chapter" file.txt

# -r = regex (treats separator as regex)
```

---

## 📚 Multiple Files

### Concatenate Reversed

**Multiple files:**

```bash
# Multiple files
tac file1.txt file2.txt

# Reverses each file separately
```

### Combined Output

**All together:**

```bash
# Combined
tac file1.txt file2.txt > output.txt

# Reverses and combines
```

---

## 🔧 Troubleshooting

### tac Not Found

**Check installation:**

```bash
# tac is part of coreutils
# Usually pre-installed

# Check tac
which tac
```

---

## 📝 Summary

This guide covered tac usage, file reversal, and reverse file display for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[cat Guide](Linux-cat-Guide)** - Display files
- **[head Guide](Linux-head-tail-Guide)** - View file beginnings
- **[tail Guide](Linux-head-tail-Guide)** - View file endings
- **tac Documentation**: `man tac`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*
