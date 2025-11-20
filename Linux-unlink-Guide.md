# 🔗 Linux unlink Guide

Complete beginner-friendly guide to unlink on Linux, covering Arch Linux, CachyOS, and other distributions including file deletion, link removal, and file system operations.

---

## 📋 Table of Contents

1. [unlink Basics](#unlink-basics)
2. [Deleting Files](#deleting-files)
3. [Removing Links](#removing-links)
4. [Single File Only](#single-file-only)
5. [Troubleshooting](#troubleshooting)

---

## 🔗 unlink Basics

### Delete File

**Basic usage:**

```bash
# Delete file
unlink file.txt

# Removes file (single file only)
```

### Remove Link

**Remove symlink:**

```bash
# Remove symbolic link
unlink symlink

# Removes link (not target)
```

---

## 🗑️ Deleting Files

### Single File

**One file:**

```bash
# Delete single file
unlink file.txt

# Removes file.txt
```

### Cannot Delete Directories

**Directories not allowed:**

```bash
# Cannot delete directories
unlink directory/

# Error: "cannot unlink 'directory/': Is a directory"
```

---

## 🔗 Removing Links

### Symbolic Links

**Remove symlink:**

```bash
# Remove symbolic link
unlink symlink

# Removes link, not target file
```

### Hard Links

**Remove hard link:**

```bash
# Remove hard link
unlink hardlink

# Removes link reference
```

---

## ⚠️ Single File Only

### One at a Time

**Single file:**

```bash
# Only one file
unlink file1.txt

# Cannot do:
# unlink file1.txt file2.txt  # Error
```

### Use rm for Multiple

**Multiple files:**

```bash
# For multiple files, use rm
rm file1.txt file2.txt file3.txt

# unlink only handles one file
```

---

## 🔧 Troubleshooting

### unlink Not Found

**Check installation:**

```bash
# unlink is part of coreutils
# Usually pre-installed

# Check unlink
which unlink
```

---

## 📝 Summary

This guide covered unlink usage, file deletion, and link removal for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[rm Guide](Linux-rm-Guide)** - Remove files and directories
- **[ln Guide](Linux-ln-Guide)** - Create links
- **[File Operations](Linux-File-Operations)** - File management
- **unlink Documentation**: `man unlink`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

