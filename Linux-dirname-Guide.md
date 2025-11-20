# 📂 Linux dirname Guide

Complete beginner-friendly guide to dirname on Linux, covering Arch Linux, CachyOS, and other distributions including extracting directory paths, path manipulation, and directory operations.

---

## 📋 Table of Contents

1. [Understanding dirname](#understanding-dirname)
2. [dirname Basics](#dirname-basics)
3. [Extracting Directories](#extracting-directories)
4. [Path Manipulation](#path-manipulation)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding dirname

### What is dirname?

**dirname** extracts directory from path.

**Uses:**
- **Get directory**: Extract directory path
- **Remove filename**: Strip filename
- **Path manipulation**: Process paths
- **Scripts**: Use in automation

**Why it matters:**
- **Path processing**: Extract directories
- **Scripting**: Process file paths
- **Directory operations**: Work with directories

---

## 📂 dirname Basics

### Extract Directory

**Basic usage:**

```bash
# Extract directory
dirname /path/to/file.txt

# Output: /path/to
```

### Multiple Paths

**Process several:**

```bash
# Multiple paths
dirname /path/to/file1.txt /path/to/file2.txt

# Directory for each
```

---

## 📁 Extracting Directories

### From Variable

**In scripts:**

```bash
#!/bin/bash
FILE="/path/to/file.txt"
DIR=$(dirname "$FILE")
echo "Directory: $DIR"
```

### From Command

**With command:**

```bash
# From find
find . -name "*.txt" | xargs -I {} dirname {}

# Gets directories
```

---

## 🔧 Path Manipulation

### Combine with basename

**Together:**

```bash
#!/bin/bash
FILE="/path/to/file.txt"
DIR=$(dirname "$FILE")
NAME=$(basename "$FILE")
echo "Directory: $DIR"
echo "Filename: $NAME"
```

---

## 🔧 Troubleshooting

### dirname Not Found

**Check installation:**

```bash
# Check dirname
which dirname

# Usually in coreutils
# Install if missing
sudo pacman -S coreutils
```

---

## 📝 Summary

This guide covered dirname usage, directory extraction, and path manipulation for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[basename Guide](Linux-basename-Guide)** - Extract filename
- **[realpath Guide](Linux-realpath-Guide)** - Resolve paths
- **dirname Documentation**: `man dirname`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

