# 🔍 Linux pgrep Guide

Complete beginner-friendly guide to pgrep on Linux, covering Arch Linux, CachyOS, and other distributions including finding processes by name, pattern matching, and process searching.

---

## 📋 Table of Contents

1. [Understanding pgrep](#understanding-pgrep)
2. [pgrep Basics](#pgrep-basics)
3. [Pattern Matching](#pattern-matching)
4. [Process Information](#process-information)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding pgrep

### What is pgrep?

**pgrep** finds processes by name.

**Uses:**
- **Find processes**: Search for processes
- **Pattern matching**: Match process names
- **Process search**: Search running processes
- **PID lookup**: Get process IDs

**Why it matters:**
- **Process finding**: Find processes easily
- **Pattern matching**: Match multiple processes
- **Process management**: Manage processes

---

## 🔍 pgrep Basics

### Find Process

**Basic usage:**

```bash
# Find process by name
pgrep process-name

# Returns PIDs
```

### List Names

**Show names:**

```bash
# Show process names
pgrep -l process-name

# -l = list (shows name and PID)
```

---

## 🔎 Pattern Matching

### Full Command Line

**Match full command:**

```bash
# Match full command line
pgrep -f "pattern"

# -f = full command line
```

### Exact Match

**Exact name:**

```bash
# Exact match
pgrep -x process-name

# -x = exact match
```

---

## 📊 Process Information

### Count Processes

**Count matches:**

```bash
# Count processes
pgrep -c process-name

# -c = count (number of matches)
```

### User Filter

**Filter by user:**

```bash
# Processes by user
pgrep -u username process-name

# -u = user
```

---

## 🔧 Troubleshooting

### No Processes Found

**Check pattern:**

```bash
# Verify pattern
ps aux | grep process-name

# Check if process exists
```

---

## 📝 Summary

This guide covered pgrep usage, process searching, and pattern matching for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[pkill Guide](Linux-pkill-Guide)** - Kill by name
- **[ps Guide](PS-Process-Management)** - Process listing
- **[Process Management](Linux-Process-Management)** - Process management
- **pgrep Documentation**: `man pgrep`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

