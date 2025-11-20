# 🔍 Linux which Guide

Complete beginner-friendly guide to which on Linux, covering Arch Linux, CachyOS, and other distributions including finding command locations, executable paths, and command resolution.

---

## 📋 Table of Contents

1. [Understanding which](#understanding-which)
2. [which Basics](#which-basics)
3. [Finding Commands](#finding-commands)
4. [Path Resolution](#path-resolution)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding which

### What is which?

**which** locates commands in PATH.

**Uses:**
- **Find commands**: Locate executable files
- **Check availability**: See if command exists
- **Path resolution**: Find command path
- **Debugging**: Troubleshoot command issues

**Why it matters:**
- **Command location**: Find where commands are
- **Path debugging**: Debug PATH issues
- **Scripts**: Verify command availability

---

## 🔍 which Basics

### Find Command

**Basic usage:**

```bash
# Find command
which ls

# Output: /usr/bin/ls
```

### Multiple Commands

**Find several:**

```bash
# Find multiple
which ls cat grep

# Path for each
```

---

## 🔎 Finding Commands

### All Matches

**Show all:**

```bash
# Show all matches
which -a python

# Shows all python executables in PATH
```

### Silent Mode

**Check existence:**

```bash
# Check if exists (script)
if which command > /dev/null 2>&1; then
    echo "Command exists"
fi
```

---

## 🛤️ Path Resolution

### PATH Check

**Verify PATH:**

```bash
# Check PATH
echo $PATH

# Then find command
which command
```

### In Scripts

**Use in scripts:**

```bash
#!/bin/bash
CMD=$(which mycommand)
if [ -n "$CMD" ]; then
    echo "Found: $CMD"
else
    echo "Not found"
fi
```

---

## 🔧 Troubleshooting

### Command Not Found

**Check PATH:**

```bash
# Verify command exists
which command

# Check if in PATH
echo $PATH | grep -o '[^:]*'

# Or use whereis
whereis command
```

---

## 📝 Summary

This guide covered which usage, command location, and path resolution for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[whereis Guide](Linux-whereis-Guide)** - Find commands and files
- **[locate Guide](Linux-locate-Guide)** - Find files by name
- **[find Guide](Find-Command-Guide)** - Advanced file searching
- **which Documentation**: `man which`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

