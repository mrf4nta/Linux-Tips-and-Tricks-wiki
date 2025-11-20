# 🛤️ Linux realpath Guide

Complete beginner-friendly guide to realpath on Linux, covering Arch Linux, CachyOS, and other distributions including absolute path resolution, canonical paths, and path normalization.

---

## 📋 Table of Contents

1. [realpath Basics](#realpath-basics)
2. [Path Resolution](#path-resolution)
3. [Canonical Paths](#canonical-paths)
4. [Multiple Paths](#multiple-paths)
5. [Troubleshooting](#troubleshooting)

---

## 🛤️ realpath Basics

### Resolve Path

**Basic usage:**

```bash
# Resolve path
realpath file.txt

# Returns absolute canonical path
```

### Relative Path

**Relative to absolute:**

```bash
# Relative path
realpath ../file.txt

# Converts to absolute path
```

---

## 📍 Path Resolution

### Absolute Path

**Get absolute:**

```bash
# Absolute path
realpath file.txt

# Output: /full/path/to/file.txt
```

### Symbolic Links

**Follow links:**

```bash
# Follow symbolic links
realpath symlink

# Resolves to real file path
```

---

## 🔗 Canonical Paths

### Canonical Form

**Canonical path:**

```bash
# Canonical path
realpath /path/to/file

# Returns canonical absolute path
```

### Remove Components

**Clean path:**

```bash
# Remove . and ..
realpath /path/./to/../file

# Output: /path/file
```

---

## 📚 Multiple Paths

### Multiple Files

**Multiple paths:**

```bash
# Multiple paths
realpath file1.txt file2.txt

# Resolves each path
```

### From Input

**Pipe input:**

```bash
# From input
echo -e "file1.txt\nfile2.txt" | xargs realpath

# Resolves each path
```

---

## 🔧 Troubleshooting

### realpath Not Found

**Check installation:**

```bash
# realpath is part of coreutils
# Usually pre-installed

# Check realpath
which realpath
```

---

## 📝 Summary

This guide covered realpath usage, absolute path resolution, and canonical paths for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[readlink Guide](Linux-readlink-Guide)** - Symbolic link resolution
- **[pwd Guide](Linux-pwd-Guide)** - Print working directory
- **[cd Guide](Linux-cd-Guide)** - Change directory
- **realpath Documentation**: `man realpath`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*
