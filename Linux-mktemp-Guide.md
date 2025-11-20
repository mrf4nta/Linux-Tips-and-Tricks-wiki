# 📁 Linux mktemp Guide

Complete beginner-friendly guide to mktemp on Linux, covering Arch Linux, CachyOS, and other distributions including temporary file creation, secure temp files, and temporary directories.

---

## 📋 Table of Contents

1. [mktemp Basics](#mktemp-basics)
2. [Temporary Files](#temporary-files)
3. [Temporary Directories](#temporary-directories)
4. [Template Format](#template-format)
5. [Troubleshooting](#troubleshooting)

---

## 📁 mktemp Basics

### Create Temp File

**Basic usage:**

```bash
# Create temporary file
mktemp

# Creates file in /tmp/
# Returns filename
```

### Use in Script

**Assign to variable:**

```bash
# In script
TEMP_FILE=$(mktemp)
echo "Data" > "$TEMP_FILE"
# Use file
rm "$TEMP_FILE"
```

---

## 📄 Temporary Files

### Default Location

**System temp:**

```bash
# Creates in /tmp/
mktemp

# Output: /tmp/tmp.XXXXXX
```

### Custom Location

**Specify directory:**

```bash
# Custom location
mktemp /tmp/myfile.XXXXXX

# Creates in specified location
```

---

## 📂 Temporary Directories

### Create Directory

**Temp directory:**

```bash
# Create directory
mktemp -d

# -d = directory (creates directory)
```

### Use Directory

**In script:**

```bash
# Create temp directory
TEMP_DIR=$(mktemp -d)
cd "$TEMP_DIR"
# Use directory
cd -
rm -r "$TEMP_DIR"
```

---

## 🎨 Template Format

### Template Pattern

**Custom template:**

```bash
# Template format
mktemp /tmp/myscript.XXXXXX

# X's replaced with random characters
```

### Multiple X's

**More randomness:**

```bash
# More X's = more random
mktemp /tmp/file.XXXXXXXXXX

# More random characters
```

---

## 🔧 Troubleshooting

### mktemp Not Found

**Check installation:**

```bash
# mktemp is part of coreutils
# Usually pre-installed

# Check mktemp
which mktemp
```

---

## 📝 Summary

This guide covered mktemp usage, temporary file creation, and secure temp files for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Bash Scripting Guide](Linux-Bash-Scripting-Guide)** - Scripting basics
- **[File Operations](Linux-File-Operations)** - File management
- **mktemp Documentation**: `man mktemp`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

