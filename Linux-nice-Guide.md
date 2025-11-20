# ⚡ Linux nice Guide

Complete beginner-friendly guide to nice on Linux, covering Arch Linux, CachyOS, and other distributions including process priority, CPU scheduling, and performance tuning.

---

## 📋 Table of Contents

1. [Understanding nice](#understanding-nice)
2. [nice Basics](#nice-basics)
3. [Setting Priority](#setting-priority)
4. [Priority Levels](#priority-levels)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding nice

### What is nice?

**nice** sets process priority.

**Uses:**
- **Set priority**: Change process priority
- **CPU scheduling**: Control CPU access
- **Performance tuning**: Tune process performance
- **Resource management**: Manage resources

**Why it matters:**
- **Performance**: Control process priority
- **Resource management**: Manage CPU usage
- **System stability**: Maintain system stability

---

## ⚡ nice Basics

### Run with Priority

**Basic usage:**

```bash
# Run with nice priority
nice command

# Default nice value: 10
```

### Set Nice Value

**Specify value:**

```bash
# Set nice value
nice -n 15 command

# -n = nice value (higher = lower priority)
```

---

## 📊 Setting Priority

### Nice Values

**Value range:**

```bash
# Nice range: -20 to 19
# -20 = highest priority
# 19 = lowest priority

# High priority
nice -n -10 command

# Low priority
nice -n 15 command
```

### Change Existing

**Modify priority:**

```bash
# Change existing process (use renice)
renice 10 -p 1234

# Changes process 1234 to nice 10
```

---

## 🔢 Priority Levels

### High Priority

**Increase priority:**

```bash
# High priority (requires root)
sudo nice -n -10 command

# Negative values need root
```

### Low Priority

**Decrease priority:**

```bash
# Low priority
nice -n 19 command

# Lowest priority
```

---

## 🔧 Troubleshooting

### Permission Denied

**Use sudo:**

```bash
# Negative nice values need root
sudo nice -n -10 command

# Or use renice
sudo renice -10 -p PID
```

---

## 📝 Summary

This guide covered nice usage, process priority, and CPU scheduling for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[renice Guide](Linux-renice-Guide)** - Change priority
- **[Process Management](Linux-Process-Management)** - Process management
- **[Performance Tuning](Linux-Performance-Tuning)** - Performance optimization
- **nice Documentation**: `man nice`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

