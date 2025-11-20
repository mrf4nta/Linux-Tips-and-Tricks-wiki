# 🔍 Linux systemd-delta Guide

Complete beginner-friendly guide to systemd-delta on Linux, covering Arch Linux, CachyOS, and other distributions including configuration file overrides, systemd file management, and configuration analysis.

---

## 📋 Table of Contents

1. [Understanding systemd-delta](#understanding-systemd-delta)
2. [systemd-delta Basics](#systemd-delta-basics)
3. [Configuration Overrides](#configuration-overrides)
4. [File Analysis](#file-analysis)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding systemd-delta

### What is systemd-delta?

**systemd-delta** shows overridden configuration files.

**Uses:**
- **Find overrides**: Find configuration overrides
- **Configuration analysis**: Analyze configuration
- **File management**: Manage config files
- **System understanding**: Understand system config

**Why it matters:**
- **Configuration tracking**: Track config changes
- **Override detection**: Find overridden files
- **System management**: Manage system configuration

---

## 🔍 systemd-delta Basics

### Show Overrides

**Basic usage:**

```bash
# Show all overrides
systemd-delta

# Shows overridden configuration files
```

### Override Types

**Types shown:**

```bash
# Shows:
# - Masked files
# - Redirected files
# - Extended files
# - Overridden files
```

---

## 📄 Configuration Overrides

### Masked Files

**Masked units:**

```bash
# Find masked files
systemd-delta | grep masked

# Shows masked unit files
```

### Extended Files

**Extended configs:**

```bash
# Find extended files
systemd-delta | grep extended

# Shows extended configuration files
```

---

## 🔎 File Analysis

### Specific Type

**Filter by type:**

```bash
# Show only overridden
systemd-delta --type=overridden

# Shows only overridden files
```

### Verbose Output

**Detailed info:**

```bash
# Verbose output
systemd-delta --diff=yes

# Shows diff of changes
```

---

## 🔧 Troubleshooting

### systemd-delta Not Found

**Check systemd:**

```bash
# systemd-delta is part of systemd
# Usually pre-installed on systemd systems

# Check systemd
systemctl --version
```

---

## 📝 Summary

This guide covered systemd-delta usage, configuration analysis, and override detection for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[System Configuration](Linux-System-Configuration)** - System setup
- **[systemd Advanced](Linux-Systemd-Advanced)** - Advanced systemd
- **systemd-delta Documentation**: `man systemd-delta`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

