# 📍 Linux realpath Guide

Complete beginner-friendly guide to realpath on Linux, covering Arch Linux, CachyOS, and other distributions including resolving absolute paths, canonical paths, and path normalization.

---

## 📋 Table of Contents

1. [Understanding realpath](#understanding-realpath)
2. [realpath Basics](#realpath-basics)
3. [Path Resolution](#path-resolution)
4. [Practical Examples](#practical-examples)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding realpath

### What is realpath?

**realpath** resolves absolute canonical paths.

**Uses:**
- **Absolute paths**: Get full path
- **Resolve symlinks**: Follow all links
- **Normalize paths**: Clean up paths
- **Scripts**: Use in automation

**Why it matters:**
- **Path resolution**: Get real paths
- **Symlink resolution**: Follow all links
- **Scripting**: Reliable paths in scripts

---

## 📍 realpath Basics

### Resolve Path

**Basic usage:**

```bash
# Resolve path
realpath file.txt

# Shows absolute canonical path
```

### Relative Paths

**Resolve relative:**

```bash
# Resolve relative path
realpath ../file.txt

# Converts to absolute
```

---

## 🔍 Path Resolution

### Follow Symlinks

**Resolve links:**

```bash
# Follow all symlinks
realpath link.txt

# Resolves entire chain
```

### Without Symlinks

**Don't follow:**

```bash
# Don't resolve symlinks
realpath -s file.txt

# -s = no symlinks
```

---

## 💡 Practical Examples

### In Scripts

**Use in scripts:**

```bash
#!/bin/bash
SCRIPT_DIR=$(realpath "$(dirname "$0")")
echo "Script directory: $SCRIPT_DIR"
```

### Path Normalization

**Clean paths:**

```bash
# Normalize path
realpath ./.././file.txt

# Removes . and ..
```

---

## 🔧 Troubleshooting

### File Not Found

**Check path:**

```bash
# Verify file exists
ls -la file.txt

# Check permissions
stat file.txt
```

---

## 📝 Summary

This guide covered realpath usage, path resolution, and canonical paths for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[readlink Guide](Linux-readlink-Guide)** - Read link targets
- **[pwd Guide](Linux-pwd-Guide)** - Current directory
- **[cd Guide](Linux-cd-Guide)** - Change directory
- **realpath Documentation**: `man realpath`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

