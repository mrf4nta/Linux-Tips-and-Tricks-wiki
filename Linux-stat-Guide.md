# 📊 Linux stat Guide

Complete beginner-friendly guide to stat on Linux, covering Arch Linux, CachyOS, and other distributions including file statistics, file information, and detailed file metadata.

---

## 📋 Table of Contents

1. [stat Basics](#stat-basics)
2. [File Information](#file-information)
3. [Format Options](#format-options)
4. [Multiple Files](#multiple-files)
5. [Troubleshooting](#troubleshooting)

---

## 📊 stat Basics

### File Statistics

**Basic usage:**

```bash
# File statistics
stat file.txt

# Shows detailed file information
```

### Directory Statistics

**Directory info:**

```bash
# Directory statistics
stat directory/

# Shows directory information
```

---

## 📄 File Information

### Detailed Output

**Complete info:**

```bash
# Detailed information
stat file.txt

# Shows:
# - Size
# - Blocks
# - IO Block
# - Device
# - Inode
# - Links
# - Access
# - Modify
# - Change times
```

### Follow Links

**Follow symlinks:**

```bash
# Follow symbolic links
stat -L symlink

# -L = follow (shows target file info)
```

---

## 🎨 Format Options

### Custom Format

**Format string:**

```bash
# Custom format
stat -c "%n %s" file.txt

# -c = format
# %n = filename
# %s = size
```

### Format Specifiers

**Common formats:**

```bash
# %n = filename
# %s = size
# %U = user name
# %G = group name
# %a = access rights (octal)
# %A = access rights (human)
```

---

## 📚 Multiple Files

### Multiple Files

**Multiple stats:**

```bash
# Multiple files
stat file1.txt file2.txt

# Shows stats for each file
```

### From Input

**Pipe input:**

```bash
# From input
ls *.txt | xargs stat

# Stats for all .txt files
```

---

## 🔧 Troubleshooting

### stat Not Found

**Check installation:**

```bash
# stat is part of coreutils
# Usually pre-installed

# Check stat
which stat
```

---

## 📝 Summary

This guide covered stat usage, file statistics, and file information for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[file Guide](Linux-file-Guide)** - File type detection
- **[ls Guide](Linux-ls-Guide)** - List files
- **[File Operations](Linux-File-Operations)** - File management
- **stat Documentation**: `man stat`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*
