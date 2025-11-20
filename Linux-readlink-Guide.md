# 🔗 Linux readlink Guide

Complete beginner-friendly guide to readlink on Linux, covering Arch Linux, CachyOS, and other distributions including symbolic link resolution, link target reading, and path resolution.

---

## 📋 Table of Contents

1. [readlink Basics](#readlink-basics)
2. [Reading Links](#reading-links)
3. [Canonical Paths](#canonical-paths)
4. [Multiple Links](#multiple-links)
5. [Troubleshooting](#troubleshooting)

---

## 🔗 readlink Basics

### Read Link Target

**Basic usage:**

```bash
# Read link target
readlink symlink

# Shows target of symbolic link
```

### Absolute Path

**Full path:**

```bash
# Absolute path
readlink -f symlink

# -f = canonicalize (follows all links)
```

---

## 📖 Reading Links

### Simple Link

**Basic link:**

```bash
# Read link
readlink /path/to/symlink

# Output: target path
```

### Relative Link

**Relative target:**

```bash
# Relative link
readlink symlink

# Shows relative target path
```

---

## 🛤️ Canonical Paths

### Follow All Links

**Canonical path:**

```bash
# Follow all links
readlink -f symlink

# -f = canonicalize (resolves all links)
```

### Real Path

**Real file path:**

```bash
# Get real path
readlink -f /path/to/link

# Returns absolute path to real file
```

---

## 🔗 Multiple Links

### Chain Resolution

**Link chains:**

```bash
# Follow link chain
readlink -f link1

# Resolves: link1 -> link2 -> target
```

### No Follow

**Don't follow:**

```bash
# Don't follow (default)
readlink symlink

# Shows immediate target only
```

---

## 🔧 Troubleshooting

### readlink Not Found

**Check installation:**

```bash
# readlink is part of coreutils
# Usually pre-installed

# Check readlink
which readlink
```

---

## 📝 Summary

This guide covered readlink usage, symbolic link resolution, and path resolution for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[realpath Guide](Linux-realpath-Guide)** - Absolute path resolution
- **[ln Guide](Linux-ln-Guide)** - Create links
- **[File Operations](Linux-File-Operations)** - File management
- **readlink Documentation**: `man readlink`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*
