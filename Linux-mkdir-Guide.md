# 📁 Linux mkdir Guide

Complete beginner-friendly guide to mkdir on Linux, covering Arch Linux, CachyOS, and other distributions including creating directories, nested directories, and directory permissions.

---

## 📋 Table of Contents

1. [Understanding mkdir](#understanding-mkdir)
2. [mkdir Basics](#mkdir-basics)
3. [Creating Directories](#creating-directories)
4. [Directory Permissions](#directory-permissions)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding mkdir

### What is mkdir?

**mkdir** (make directory) creates directories.

**Uses:**
- **Create directories**: Make new folders
- **Organize files**: Structure filesystem
- **Nested directories**: Create directory trees
- **Project setup**: Set up project structure

**Why it matters:**
- **File organization**: Organize files
- **Project management**: Create project structure
- **System setup**: Set up directories

---

## 📁 mkdir Basics

### Create Directory

**Basic usage:**

```bash
# Create directory
mkdir directory-name

# Create with path
mkdir /path/to/directory
```

### Multiple Directories

**Create several:**

```bash
# Create multiple
mkdir dir1 dir2 dir3

# All created
```

---

## 🌳 Creating Directories

### Nested Directories

**Create tree:**

```bash
# Create parent directories
mkdir -p parent/child/grandchild

# -p creates parents if needed
```

### Verbose Output

**Show creation:**

```bash
# Verbose mode
mkdir -v directory-name

# Shows what's created
```

---

## 🔐 Directory Permissions

### Set Permissions

**With permissions:**

```bash
# Create with permissions
mkdir -m 755 directory-name

# Or
mkdir -m u=rwx,g=rx,o=rx directory-name
```

---

## 🔧 Troubleshooting

### Permission Denied

**Fix permissions:**

```bash
# Check permissions
ls -ld parent-directory

# Use sudo if needed
sudo mkdir /path/to/directory
```

---

## 📝 Summary

This guide covered mkdir usage, directory creation, and permissions for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[rmdir Guide](Linux-rmdir-Guide)** - Remove directories
- **[ls Guide](Linux-ls-Guide)** - List directories
- **[cd Guide](Linux-cd-Guide)** - Navigate directories
- **mkdir Documentation**: `man mkdir`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

