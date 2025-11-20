# 🔄 Linux unexpand Guide

Complete beginner-friendly guide to unexpand on Linux, covering Arch Linux, CachyOS, and other distributions including converting spaces to tabs, text formatting, and whitespace conversion.

---

## 📋 Table of Contents

1. [unexpand Basics](#unexpand-basics)
2. [Space to Tab Conversion](#space-to-tab-conversion)
3. [Tab Stops](#tab-stops)
4. [File Processing](#file-processing)
5. [Troubleshooting](#troubleshooting)

---

## 🔄 unexpand Basics

### Convert Spaces

**Basic usage:**

```bash
# Convert spaces to tabs
unexpand file.txt

# Converts leading spaces to tabs
```

### Default Behavior

**Leading spaces:**

```bash
# Only leading spaces
unexpand file.txt

# Converts leading spaces to tabs
```

---

## 🔢 Space to Tab Conversion

### All Spaces

**Convert all:**

```bash
# Convert all spaces
unexpand -a file.txt

# -a = all (converts all spaces)
```

### Leading Only

**Default (leading):**

```bash
# Leading spaces only (default)
unexpand file.txt

# Only converts leading spaces
```

---

## 📏 Tab Stops

### Custom Tab Stops

**Set tab width:**

```bash
# Custom tab stops
unexpand -t 4 file.txt

# -t = tabs (4 spaces per tab)
```

### Multiple Stops

**Multiple stops:**

```bash
# Multiple tab stops
unexpand -t 4,8,12 file.txt

# Tab stops at columns 4, 8, 12
```

---

## 📄 File Processing

### In Place

**Modify file:**

```bash
# In place (GNU extension)
unexpand -a file.txt > file.txt.tmp
mv file.txt.tmp file.txt

# Or use sponge (from moreutils)
unexpand -a file.txt | sponge file.txt
```

### Output to File

**Save to file:**

```bash
# Output to file
unexpand -a file.txt > output.txt

# Saves converted file
```

---

## 🔧 Troubleshooting

### unexpand Not Found

**Check installation:**

```bash
# unexpand is part of coreutils
# Usually pre-installed

# Check unexpand
which unexpand
```

---

## 📝 Summary

This guide covered unexpand usage, space-to-tab conversion, and text formatting for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[expand Guide](Linux-expand-Guide)** - Convert tabs to spaces
- **[sed Guide](Linux-sed-awk-Guide)** - Text processing
- **[Text Processing](Linux-Text-Processing)** - Text manipulation
- **unexpand Documentation**: `man unexpand`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

