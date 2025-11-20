# 🔍 Linux strace Guide

Complete beginner-friendly guide to strace on Linux, covering Arch Linux, CachyOS, and other distributions including system call tracing, debugging, and process monitoring.

---

## 📋 Table of Contents

1. [strace Installation](#strace-installation)
2. [strace Basics](#strace-basics)
3. [Tracing System Calls](#tracing-system-calls)
4. [Filtering](#filtering)
5. [Troubleshooting](#troubleshooting)

---

## 📦 strace Installation

### Install strace

**Arch/CachyOS:**

```bash
# Install strace
sudo pacman -S strace
```

**Debian/Ubuntu:**

```bash
sudo apt install strace
```

**Fedora:**

```bash
sudo dnf install strace
```

---

## 🔍 strace Basics

### Trace Command

**Basic usage:**

```bash
# Trace command
strace ls

# Shows all system calls
```

### Trace Process

**Running process:**

```bash
# Trace running process
strace -p PID

# -p = PID (traces process by PID)
```

---

## 📊 Tracing System Calls

### System Calls

**View calls:**

```bash
# Show system calls
strace ls

# Shows:
# - open()
# - read()
# - write()
# - close()
# etc.
```

### Summary

**Statistics:**

```bash
# Summary statistics
strace -c ls

# -c = count (shows summary)
```

---

## 🔎 Filtering

### Filter Calls

**Specific calls:**

```bash
# Filter system calls
strace -e open ls

# -e = trace (only open() calls)
```

### Multiple Filters

**Multiple calls:**

```bash
# Multiple filters
strace -e open,read,write ls

# Traces multiple call types
```

---

## 🔧 Troubleshooting

### strace Not Found

**Check installation:**

```bash
# Check strace
which strace

# Install if missing
sudo pacman -S strace
```

---

## 📝 Summary

This guide covered strace usage, system call tracing, and debugging for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[ltrace Guide](Linux-ltrace-Guide)** - Library call tracing
- **[Process Management](Linux-Process-Management)** - Process monitoring
- **[Debugging](Linux-Debugging-Guide)** - Debugging tools
- **strace Documentation**: `man strace`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

