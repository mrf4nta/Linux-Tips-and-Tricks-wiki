# 📄 Linux file Guide

Complete beginner-friendly guide to file on Linux, covering Arch Linux, CachyOS, and other distributions including file type detection, MIME type identification, and file classification.

---

## 📋 Table of Contents

1. [file Basics](#file-basics)
2. [File Type Detection](#file-type-detection)
3. [MIME Types](#mime-types)
4. [Multiple Files](#multiple-files)
5. [Troubleshooting](#troubleshooting)

---

## 📄 file Basics

### Detect File Type

**Basic usage:**

```bash
# Detect file type
file file.txt

# Output: file.txt: ASCII text
```

### Unknown File

**Identify unknown:**

```bash
# Identify unknown file
file unknown.bin

# Attempts to identify file type
```

---

## 🔍 File Type Detection

### Text Files

**Text detection:**

```bash
# Text file
file document.txt

# Output: ASCII text
```

### Binary Files

**Binary detection:**

```bash
# Binary file
file program.bin

# Output: ELF 64-bit LSB executable
```

---

## 🏷️ MIME Types

### MIME Output

**MIME type:**

```bash
# MIME type
file --mime-type file.txt

# Output: text/plain
```

### MIME Encoding

**MIME encoding:**

```bash
# MIME encoding
file --mime-encoding file.txt

# Output: us-ascii
```

---

## 📚 Multiple Files

### Multiple Files

**Multiple detection:**

```bash
# Multiple files
file file1.txt file2.bin

# Shows type for each file
```

### Recursive

**Directory scan:**

```bash
# Recursive scan
file -r directory/

# -r = recursive (scans directory)
```

---

## 🔧 Troubleshooting

### file Not Found

**Check installation:**

```bash
# file is usually pre-installed
# Install if missing
sudo pacman -S file
```

---

## 📝 Summary

This guide covered file usage, file type detection, and MIME type identification for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[stat Guide](Linux-stat-Guide)** - File statistics
- **[ls Guide](Linux-ls-Guide)** - List files
- **[File Operations](Linux-File-Operations)** - File management
- **file Documentation**: `man file`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*
