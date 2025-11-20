# 📋 Linux paste Guide

Complete beginner-friendly guide to paste on Linux, covering Arch Linux, CachyOS, and other distributions including merging lines, combining files, and text manipulation.

---

## 📋 Table of Contents

1. [Understanding paste](#understanding-paste)
2. [paste Basics](#paste-basics)
3. [Merging Lines](#merging-lines)
4. [Combining Files](#combining-files)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding paste

### What is paste?

**paste** merges lines from files.

**Uses:**
- **Merge lines**: Combine lines from files
- **Combine files**: Merge file contents
- **Text manipulation**: Manipulate text
- **Data processing**: Process data files

**Why it matters:**
- **File merging**: Combine files
- **Data processing**: Process data
- **Text manipulation**: Manipulate text

---

## 📋 paste Basics

### Merge Files

**Basic usage:**

```bash
# Merge files line by line
paste file1.txt file2.txt

# Lines merged with tab separator
```

### Custom Delimiter

**Use delimiter:**

```bash
# Custom delimiter
paste -d',' file1.txt file2.txt

# -d = delimiter (comma)
```

---

## 📄 Merging Lines

### Multiple Files

**Merge several:**

```bash
# Multiple files
paste file1.txt file2.txt file3.txt

# All merged
```

### Serial Mode

**One line:**

```bash
# Serial mode (one line)
paste -s file1.txt

# -s = serial (all lines on one line)
```

---

## 🔗 Combining Files

### With Delimiter

**Custom separator:**

```bash
# Space delimiter
paste -d' ' file1.txt file2.txt

# Or colon
paste -d':' file1.txt file2.txt
```

### From stdin

**With pipes:**

```bash
# From command
echo "line1" | paste - file2.txt

# - = stdin
```

---

## 🔧 Troubleshooting

### paste Not Found

**Check installation:**

```bash
# Check paste
which paste

# Usually in coreutils
# Install if missing
sudo pacman -S coreutils
```

---

## 📝 Summary

This guide covered paste usage, line merging, and file combination for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[cut Guide](Linux-cut-Guide)** - Field extraction
- **[join Guide](Linux-join-Guide)** - File joining
- **paste Documentation**: `man paste`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

