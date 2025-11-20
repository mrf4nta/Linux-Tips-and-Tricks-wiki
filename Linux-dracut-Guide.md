# 🔧 Linux dracut Guide

Complete beginner-friendly guide to dracut on Linux, covering Arch Linux, CachyOS, and other distributions including initramfs generation, boot image creation, and initramfs management.

---

## 📋 Table of Contents

1. [Understanding dracut](#understanding-dracut)
2. [dracut Installation](#dracut-installation)
3. [dracut Basics](#dracut-basics)
4. [Generating Images](#generating-images)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding dracut

### What is dracut?

**dracut** generates initramfs images.

**Uses:**
- **Generate initramfs**: Create initramfs images
- **Boot images**: Create boot images
- **Kernel modules**: Include kernel modules
- **Boot preparation**: Prepare boot images

**Note:** Used by Fedora, RHEL, and some other distributions.

---

## 📦 dracut Installation

### Install dracut

**Arch/CachyOS:**

```bash
# Install dracut
sudo pacman -S dracut
```

**Debian/Ubuntu:**

```bash
sudo apt install dracut
```

**Fedora:**

```bash
# Usually pre-installed
```

---

## 🔧 dracut Basics

### Generate Image

**Basic usage:**

```bash
# Generate initramfs
sudo dracut

# Generates for current kernel
```

### Specific Kernel

**For kernel:**

```bash
# Specific kernel
sudo dracut /boot/initramfs-6.1.0.img 6.1.0

# First arg = output
# Second arg = kernel version
```

---

## 📦 Generating Images

### Force Regeneration

**Force create:**

```bash
# Force regeneration
sudo dracut --force

# --force = overwrite existing
```

### Verbose Mode

**Show progress:**

```bash
# Verbose mode
sudo dracut --verbose

# Shows detailed output
```

---

## ⚙️ Configuration

### Modules

**Include modules:**

```bash
# Add modules
sudo dracut --add "module-name"

# Includes module in initramfs
```

### Exclude Modules

**Remove modules:**

```bash
# Exclude modules
sudo dracut --omit "module-name"

# Excludes module from initramfs
```

---

## 🔧 Troubleshooting

### dracut Not Found

**Check installation:**

```bash
# Check dracut
which dracut

# Install if missing
sudo pacman -S dracut
```

---

## 📝 Summary

This guide covered dracut usage, initramfs generation, and boot image creation for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Initramfs](Arch-Linux-Initramfs)** - Initramfs guide
- **[Kernel Management](Linux-Kernel-Management)** - Kernel management
- **[Boot Process](Arch-Linux-Boot-Process)** - Boot process guide
- **dracut Documentation**: `man dracut`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

