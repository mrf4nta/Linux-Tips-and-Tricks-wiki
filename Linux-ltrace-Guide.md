# 🔍 Linux ltrace Guide

Complete beginner-friendly guide to ltrace on Linux, covering Arch Linux, CachyOS, and other distributions including library call tracing, function calls, and debugging.

---

## 📋 Table of Contents

1. [ltrace Installation](#ltrace-installation)
2. [ltrace Basics](#ltrace-basics)
3. [Tracing Library Calls](#tracing-library-calls)
4. [Filtering](#filtering)
5. [Troubleshooting](#troubleshooting)

---

## 📦 ltrace Installation

### Install ltrace

**Arch/CachyOS:**

```bash
# Install ltrace
sudo pacman -S ltrace
```

**Debian/Ubuntu:**

```bash
sudo apt install ltrace
```

**Fedora:**

```bash
sudo dnf install ltrace
```

---

## 🔍 ltrace Basics

### Trace Command

**Basic usage:**

```bash
# Trace command
ltrace ls

# Shows library function calls
```

### Trace Process

**Running process:**

```bash
# Trace running process
ltrace -p PID

# -p = PID (traces process by PID)
```

---

## 📚 Tracing Library Calls

### Library Functions

**View calls:**

```bash
# Show library calls
ltrace ls

# Shows:
# - printf()
# - malloc()
# - strcmp()
# - etc.
```

### Summary

**Statistics:**

```bash
# Summary statistics
ltrace -c ls

# -c = count (shows summary)
```

---

## 🔎 Filtering

### Filter Functions

**Specific functions:**

```bash
# Filter functions
ltrace -e malloc ls

# -e = trace (only malloc() calls)
```

### Multiple Filters

**Multiple functions:**

```bash
# Multiple filters
ltrace -e malloc,free ls

# Traces multiple functions
```

---

## 🔧 Troubleshooting

### ltrace Not Found

**Check installation:**

```bash
# Check ltrace
which ltrace

# Install if missing
sudo pacman -S ltrace
```

---

## 📝 Summary

This guide covered ltrace usage, library call tracing, and debugging for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[strace Guide](Linux-strace-Guide)** - System call tracing
- **[Process Management](Linux-Process-Management)** - Process monitoring
- **[Debugging](Linux-Debugging-Guide)** - Debugging tools
- **ltrace Documentation**: `man ltrace`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

