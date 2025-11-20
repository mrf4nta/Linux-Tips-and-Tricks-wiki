# 📂 Linux cd Guide

Complete beginner-friendly guide to cd on Linux, covering Arch Linux, CachyOS, and other distributions including changing directories, navigation, and directory shortcuts.

---

## 📋 Table of Contents

1. [Understanding cd](#understanding-cd)
2. [cd Basics](#cd-basics)
3. [Directory Shortcuts](#directory-shortcuts)
4. [Navigation Tips](#navigation-tips)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding cd

### What is cd?

**cd** (change directory) changes current directory.

**Uses:**
- **Navigate**: Move between directories
- **Change location**: Switch directories
- **File operations**: Work in different directories
- **System navigation**: Explore filesystem

**Why it matters:**
- **Essential command**: Most used command
- **Navigation**: Move around system
- **File management**: Access different locations

---

## 📂 cd Basics

### Change Directory

**Basic usage:**

```bash
# Change to directory
cd /path/to/directory

# Change to home
cd ~

# Or
cd
```

### Relative Paths

**Relative navigation:**

```bash
# Parent directory
cd ..

# Current directory
cd .

# Subdirectory
cd subdirectory
```

---

## 🏠 Directory Shortcuts

### Home Directory

**Go home:**

```bash
# Home directory
cd ~

# Or
cd $HOME

# Or just
cd
```

### Previous Directory

**Go back:**

```bash
# Previous directory
cd -

# Returns to last directory
```

---

## 🧭 Navigation Tips

### Absolute vs Relative

**Path types:**

```bash
# Absolute path
cd /home/username/documents

# Relative path
cd documents

# From current directory
```

### Tab Completion

**Auto-complete:**

```bash
# Type part of name
cd doc<Tab>

# Auto-completes to documents/
```

---

## 🔧 Troubleshooting

### Directory Not Found

**Check path:**

```bash
# Verify directory exists
ls -la /path/to/directory

# Check current location
pwd

# List contents
ls
```

---

## 📝 Summary

This guide covered cd usage, directory navigation, and shortcuts for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[pwd Guide](Linux-pwd-Guide)** - Current directory
- **[ls Guide](Linux-ls-Guide)** - List files
- **[File Managers](Linux-File-Managers)** - GUI navigation
- **cd Documentation**: `man cd`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

