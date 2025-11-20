# ⚡ Linux renice Guide

Complete beginner-friendly guide to renice on Linux, covering Arch Linux, CachyOS, and other distributions including changing process priority, modifying nice values, and process priority management.

---

## 📋 Table of Contents

1. [Understanding renice](#understanding-renice)
2. [renice Basics](#renice-basics)
3. [Changing Priority](#changing-priority)
4. [Priority Management](#priority-management)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding renice

### What is renice?

**renice** changes priority of running processes.

**Uses:**
- **Change priority**: Modify process priority
- **Adjust nice**: Change nice value
- **Process management**: Manage process priority
- **Performance tuning**: Tune running processes

**Why it matters:**
- **Dynamic adjustment**: Change priority on the fly
- **Performance tuning**: Adjust running processes
- **Resource management**: Manage CPU usage

---

## ⚡ renice Basics

### Change Priority

**Basic usage:**

```bash
# Change priority by PID
renice 10 -p 1234

# Changes process 1234 to nice 10
```

### By Process Name

**Change by name:**

```bash
# Change by process name
renice 10 -u username

# -u = user (all user's processes)
```

---

## 🔄 Changing Priority

### Process Priority

**Set nice value:**

```bash
# Set nice value
renice 15 -p 1234

# Higher nice = lower priority
```

### User Processes

**All user processes:**

```bash
# Change all user's processes
renice 10 -u username

# All processes for user
```

---

## 📊 Priority Management

### Process Group

**Process group:**

```bash
# Change process group
renice 10 -g group-id

# -g = process group
```

### Priority Range

**Value range:**

```bash
# Nice range: -20 to 19
# -20 = highest priority (needs root)
# 19 = lowest priority

# High priority (needs root)
sudo renice -10 -p 1234
```

---

## 🔧 Troubleshooting

### Permission Denied

**Use sudo:**

```bash
# Negative nice values need root
sudo renice -10 -p 1234

# Or for other users
sudo renice 10 -u otheruser
```

---

## 📝 Summary

This guide covered renice usage, priority changes, and process management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[nice Guide](Linux-nice-Guide)** - Set initial priority
- **[Process Management](Linux-Process-Management)** - Process management
- **[Performance Tuning](Linux-Performance-Tuning)** - Performance optimization
- **renice Documentation**: `man renice`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

