# 🗑️ Linux rmmod Guide

Complete beginner-friendly guide to rmmod on Linux, covering Arch Linux, CachyOS, and other distributions including removing kernel modules, unloading drivers, and module removal.

---

## 📋 Table of Contents

1. [Understanding rmmod](#understanding-rmmod)
2. [rmmod Basics](#rmmod-basics)
3. [Removing Modules](#removing-modules)
4. [Force Removal](#force-removal)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding rmmod

### What is rmmod?

**rmmod** (remove module) unloads kernel modules.

**Uses:**
- **Remove modules**: Unload kernel modules
- **Manual removal**: Remove modules manually
- **Low-level**: Direct module removal
- **Module management**: Manage modules

**Note:** Prefer `modprobe -r` for automatic dependency handling.

---

## 🗑️ rmmod Basics

### Remove Module

**Basic usage:**

```bash
# Remove module
sudo rmmod module-name

# Unloads module
```

### Module Name

**Just name:**

```bash
# Module name only (not path)
sudo rmmod module-name

# Not: module.ko
```

---

## 🔄 Removing Modules

### Check Dependencies

**Verify dependencies:**

```bash
# Check if in use
lsmod | grep module-name

# Shows if module is loaded and used
```

### Force Removal

**Force unload:**

```bash
# Force removal (dangerous)
sudo rmmod -f module-name

# -f = force (removes even if in use)
```

---

## ⚠️ Force Removal

### Warning

**Be careful:**

```bash
# Force removal can cause issues
# Only use if necessary
sudo rmmod -f module-name

# May cause system instability
```

---

## 🔧 Troubleshooting

### Module in Use

**Check usage:**

```bash
# Check what's using module
lsmod | grep module-name

# Unload dependent modules first
sudo modprobe -r dependent-module
sudo rmmod module-name
```

---

## 📝 Summary

This guide covered rmmod usage, module removal, and low-level module management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[modprobe Guide](Linux-modprobe-Guide)** - Recommended method
- **[insmod Guide](Linux-insmod-Guide)** - Load modules
- **[Kernel Management](Linux-Kernel-Management)** - Kernel management
- **rmmod Documentation**: `man rmmod`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

