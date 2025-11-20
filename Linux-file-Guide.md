# 📄 Linux file Guide

Complete beginner-friendly guide to file on Linux, covering Arch Linux, CachyOS, and other distributions including file type detection, file identification, and MIME types.

---

## 📋 Table of Contents

1. [Understanding file](#understanding-file)
2. [file Basics](#file-basics)
3. [File Type Detection](#file-type-detection)
4. [MIME Types](#mime-types)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding file

### What is file?

**file** determines file type.

**Uses:**
- **File type**: Identify file type
- **MIME type**: Get MIME type
- **File identification**: Determine file format
- **Debugging**: Troubleshoot file issues

**Why it matters:**
- **File identification**: Know file type
- **Scripts**: Process files correctly
- **Security**: Verify file types

---

## 📄 file Basics

### Identify File

**Basic usage:**

```bash
# Identify file type
file file.txt

# Output: file.txt: ASCII text
```

### Multiple Files

**Check several:**

```bash
# Multiple files
file file1.txt file2.bin file3.jpg

# Type for each
```

---

## 🔍 File Type Detection

### Detailed Information

**More details:**

```bash
# Brief description
file -b file.txt

# -b = brief (no filename)
```

### MIME Type

**Get MIME:**

```bash
# MIME type
file -i file.txt

# Shows MIME type
```

---

## 📋 MIME Types

### MIME Output

**MIME format:**

```bash
# MIME type only
file --mime-type file.txt

# Or
file -i file.txt
```

### In Scripts

**Use in scripts:**

```bash
#!/bin/bash
MIME=$(file -i file.txt | cut -d: -f2)
echo "MIME type: $MIME"
```

---

## 🔧 Troubleshooting

### file Not Found

**Check installation:**

```bash
# Check file
which file

# Install if missing
sudo pacman -S file
```

---

## 📝 Summary

This guide covered file usage, file type detection, and MIME types for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[stat Guide](Linux-stat-Guide)** - File statistics
- **[ls Guide](Linux-ls-Guide)** - List files
- **file Documentation**: `man file`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

