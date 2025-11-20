# ⏱️ Linux uptime Guide

Complete beginner-friendly guide to uptime on Linux, covering Arch Linux, CachyOS, and other distributions including system uptime, load averages, and system status.

---

## 📋 Table of Contents

1. [uptime Basics](#uptime-basics)
2. [System Uptime](#system-uptime)
3. [Load Averages](#load-averages)
4. [Additional Information](#additional-information)
5. [Troubleshooting](#troubleshooting)

---

## ⏱️ uptime Basics

### Show Uptime

**Basic usage:**

```bash
# Show system uptime
uptime

# Shows:
# - Current time
# - System uptime
# - Number of users
# - Load averages
```

### Simple Format

**Just uptime:**

```bash
# Simple format
uptime -s

# -s = since (shows when system started)
```

---

## 📊 System Uptime

### Uptime Information

**System status:**

```bash
# Uptime output
uptime

# Example: "up 5 days, 3 hours, 15 minutes"
```

### Since Boot

**Boot time:**

```bash
# When system started
uptime -s

# Shows: "2024-01-15 10:30:00"
```

---

## 📈 Load Averages

### Load Average

**System load:**

```bash
# Load averages shown in uptime
uptime

# Shows: load average: 0.50, 0.75, 1.00
# 1 min, 5 min, 15 min averages
```

### Understanding Load

**Load interpretation:**

```bash
# Load average meaning:
# - 1.00 = 100% CPU usage
# - 0.50 = 50% CPU usage
# - 2.00 = 200% (2 CPUs fully loaded)
```

---

## 📋 Additional Information

### Pretty Format

**Human-readable:**

```bash
# Pretty format
uptime -p

# -p = pretty (human-readable format)
```

### Version

**Version info:**

```bash
# Version information
uptime -V

# -V = version (shows version)
```

---

## 🔧 Troubleshooting

### uptime Not Found

**Check installation:**

```bash
# uptime is part of procps
# Usually pre-installed

# Check uptime
which uptime
```

---

## 📝 Summary

This guide covered uptime usage, system uptime, and load averages for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[System Monitoring](Linux-System-Monitoring)** - System monitoring
- **[htop Guide](Linux-htop-Guide)** - Process monitoring
- **[top Guide](Free-Top-Resource-Monitoring)** - Resource monitoring
- **uptime Documentation**: `man uptime`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

