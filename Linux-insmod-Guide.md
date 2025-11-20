# 📦 Linux insmod Guide

Complete beginner-friendly guide to insmod on Linux, covering Arch Linux, CachyOS, and other distributions including loading kernel modules, manual module loading, and low-level module management.

---

## 📋 Table of Contents

1. [Understanding insmod](#understanding-insmod)
2. [insmod Basics](#insmod-basics)
3. [Loading Modules](#loading-modules)
4. [Module Options](#module-options)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding insmod

### What is insmod?

**insmod** (insert module) loads kernel modules.

**Uses:**
- **Load modules**: Insert kernel modules
- **Manual loading**: Load modules manually
- **Low-level**: Direct module loading
- **Module management**: Manage modules

**Note:** Prefer `modprobe` for automatic dependency handling.

---

## 📦 insmod Basics

### Load Module

**Basic usage:**

```bash
# Load module
sudo insmod /path/to/module.ko

# Loads module directly
```

### Module Path

**Full path:**

```bash
# Full path to module
sudo insmod /lib/modules/$(uname -r)/kernel/drivers/module.ko

# Requires full path
```

---

## 📥 Loading Modules

### With Options

**Module options:**

```bash
# Load with options
sudo insmod module.ko option1=value1 option2=value2

# Passes options to module
```

### Verbose Mode

**Show details:**

```bash
# Verbose mode
sudo insmod -v module.ko

# -v = verbose (shows details)
```

---

## ⚙️ Module Options

### Check Options

**View options:**

```bash
# Check module options
modinfo module-name

# Shows available options
```

### Set Options

**Pass options:**

```bash
# Set module options
sudo insmod module.ko param=value

# Sets parameter value
```

---

## 🔧 Troubleshooting

### Module Not Found

**Check path:**

```bash
# Verify module exists
find /lib/modules -name "module.ko"

# Check full path
ls -la /lib/modules/$(uname -r)/kernel/
```

---

## 📝 Summary

This guide covered insmod usage, module loading, and low-level module management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[modprobe Guide](Linux-modprobe-Guide)** - Recommended method
- **[rmmod Guide](Linux-rmmod-Guide)** - Remove modules
- **[Kernel Management](Linux-Kernel-Management)** - Kernel management
- **insmod Documentation**: `man insmod`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

