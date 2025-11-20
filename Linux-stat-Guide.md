# 📊 Linux stat Guide

Complete beginner-friendly guide to stat on Linux, covering Arch Linux, CachyOS, and other distributions including file information, file statistics, and detailed file properties.

---

## 📋 Table of Contents

1. [Understanding stat](#understanding-stat)
2. [stat Basics](#stat-basics)
3. [File Information](#file-information)
4. [Format Options](#format-options)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding stat

### What is stat?

**stat** displays file statistics.

**Uses:**
- **File info**: Get detailed file information
- **Permissions**: See file permissions
- **Timestamps**: View file times
- **Inode info**: Get inode details

**Why it matters:**
- **File details**: Comprehensive file info
- **Debugging**: Troubleshoot file issues
- **Scripts**: Use in automation

---

## 📊 stat Basics

### Display Statistics

**Basic usage:**

```bash
# Show file stats
stat file.txt

# Shows:
# - Size
# - Blocks
# - IO Block
# - File type
# - Device
# - Inode
# - Links
# - Access
# - Modify
# - Change
# - Birth
```

### Multiple Files

**Show several:**

```bash
# Multiple files
stat file1.txt file2.txt file3.txt

# Stats for each
```

---

## 📄 File Information

### Specific Information

**Get specific data:**

```bash
# File size
stat -c%s file.txt

# File type
stat -c%F file.txt

# Permissions
stat -c%a file.txt
```

### Format Options

**Custom format:**

```bash
# Custom format
stat -c "Size: %s bytes" file.txt

# Formatted output
```

---

## ⚙️ Format Options

### Common Formats

**Format specifiers:**

```bash
# File size
stat -c%s file.txt

# Permissions (octal)
stat -c%a file.txt

# Permissions (symbolic)
stat -c%A file.txt

# Owner
stat -c%U file.txt

# Group
stat -c%G file.txt
```

---

## 🔧 Troubleshooting

### stat Not Found

**Check installation:**

```bash
# Check stat
which stat

# Usually in coreutils
# Install if missing
sudo pacman -S coreutils
```

---

## 📝 Summary

This guide covered stat usage, file statistics, and file information for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[ls Guide](Linux-ls-Guide)** - List files
- **[file Guide](Linux-file-Guide)** - File type
- **[File Management](Linux-Filesystem-Management)** - Filesystem management
- **stat Documentation**: `man stat`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

