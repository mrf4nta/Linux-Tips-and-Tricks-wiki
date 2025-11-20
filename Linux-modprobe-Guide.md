# 🔧 Linux modprobe Guide

Complete beginner-friendly guide to modprobe on Linux, covering Arch Linux, CachyOS, and other distributions including loading modules, removing modules, and kernel module management.

---

## 📋 Table of Contents

1. [Understanding modprobe](#understanding-modprobe)
2. [modprobe Basics](#modprobe-basics)
3. [Loading Modules](#loading-modules)
4. [Removing Modules](#removing-modules)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding modprobe

### What is modprobe?

**modprobe** loads and removes kernel modules.

**Uses:**
- **Load modules**: Load kernel modules
- **Remove modules**: Unload modules
- **Module management**: Manage modules
- **Dependency handling**: Handles dependencies

**Why it matters:**
- **Module management**: Load/unload modules
- **Dependency handling**: Handles dependencies automatically
- **Driver management**: Manage drivers

---

## 🔧 modprobe Basics

### Load Module

**Basic usage:**

```bash
# Load module
sudo modprobe module-name

# Loads module and dependencies
```

### Remove Module

**Unload module:**

```bash
# Remove module
sudo modprobe -r module-name

# -r = remove (unloads module)
```

---

## 📥 Loading Modules

### With Options

**Module options:**

```bash
# Load with options
sudo modprobe module-name option=value

# Passes options to module
```

### Verbose Mode

**Show actions:**

```bash
# Verbose mode
sudo modprobe -v module-name

# -v = verbose (shows actions)
```

---

## 📤 Removing Modules

### Force Remove

**Force unload:**

```bash
# Force remove
sudo modprobe -r -f module-name

# -f = force (removes even if in use)
```

### Remove Dependencies

**Remove with dependencies:**

```bash
# Remove with dependencies
sudo modprobe -r module-name

# Automatically removes unused dependencies
```

---

## 🔧 Troubleshooting

### Module Not Found

**Check module:**

```bash
# Verify module exists
modinfo module-name

# Check module path
find /lib/modules -name "module-name.ko"
```

---

## 📝 Summary

This guide covered modprobe usage, module loading, and removal for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[lsmod Guide](Linux-lsmod-Guide)** - List modules
- **[modinfo Guide](Linux-modinfo-Guide)** - Module information
- **[Kernel Management](Linux-Kernel-Management)** - Kernel management
- **modprobe Documentation**: `man modprobe`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

