# 🔧 Linux patch Guide

Complete beginner-friendly guide to patch on Linux, covering Arch Linux, CachyOS, and other distributions including applying patches, creating patches, and patch management.

---

## 📋 Table of Contents

1. [Understanding patch](#understanding-patch)
2. [patch Basics](#patch-basics)
3. [Applying Patches](#applying-patches)
4. [Creating Patches](#creating-patches)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding patch

### What is patch?

**patch** applies patch files to files.

**Uses:**
- **Apply patches**: Update files with patches
- **Software updates**: Apply code changes
- **File modification**: Modify files via patches
- **Version updates**: Update software versions

**Why it matters:**
- **Software updates**: Apply code changes
- **File modification**: Update files
- **Version control**: Apply version changes

---

## 🔧 patch Basics

### Apply Patch

**Basic usage:**

```bash
# Apply patch
patch file.txt < patch.diff

# Or
patch -p1 < patch.diff
```

### Dry Run

**Test patch:**

```bash
# Dry run (test)
patch --dry-run file.txt < patch.diff

# Shows what would change
```

---

## 📥 Applying Patches

### From File

**Apply from file:**

```bash
# Apply patch file
patch -i patch.diff file.txt

# -i = input file
```

### Strip Paths

**Path stripping:**

```bash
# Strip path components
patch -p1 < patch.diff

# -p1 = strip 1 directory level
```

---

## 📤 Creating Patches

### Generate Patch

**Create patch:**

```bash
# Create patch with diff
diff -u old.txt new.txt > patch.diff

# Unified format
```

### From Directory

**Directory patch:**

```bash
# Create from directories
diff -ur old/ new/ > patch.diff

# Recursive unified
```

---

## 🔧 Troubleshooting

### patch Errors

**Fix issues:**

```bash
# Check patch format
head patch.diff

# Verify file exists
ls -la file.txt

# Check permissions
ls -l file.txt
```

---

## 📝 Summary

This guide covered patch usage, applying patches, and patch management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[diff Guide](Linux-diff-Guide)** - Creating patches
- **[Git Guide](Linux-Git-Guide)** - Version control
- **patch Documentation**: `man patch`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

