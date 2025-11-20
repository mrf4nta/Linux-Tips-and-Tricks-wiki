# 🔧 Linux grub-mkconfig Guide

Complete beginner-friendly guide to grub-mkconfig on Linux, covering Arch Linux, CachyOS, and other distributions including GRUB configuration generation, boot menu creation, and GRUB setup.

---

## 📋 Table of Contents

1. [Understanding grub-mkconfig](#understanding-grub-mkconfig)
2. [grub-mkconfig Basics](#grub-mkconfig-basics)
3. [Generating Configuration](#generating-configuration)
4. [GRUB Configuration](#grub-configuration)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding grub-mkconfig

### What is grub-mkconfig?

**grub-mkconfig** generates GRUB configuration.

**Uses:**
- **Generate config**: Create GRUB configuration
- **Boot menu**: Generate boot menu
- **Kernel detection**: Detect installed kernels
- **GRUB setup**: Set up GRUB bootloader

**Why it matters:**
- **Boot configuration**: Configure boot menu
- **Kernel updates**: Update after kernel install
- **GRUB management**: Manage GRUB bootloader

---

## 🔧 grub-mkconfig Basics

### Generate Config

**Basic usage:**

```bash
# Generate GRUB configuration
sudo grub-mkconfig -o /boot/grub/grub.cfg

# -o = output (config file)
```

### Preview Output

**Test generation:**

```bash
# Preview (no write)
sudo grub-mkconfig

# Shows config without writing
```

---

## 📝 Generating Configuration

### Standard Location

**Default output:**

```bash
# Standard location
sudo grub-mkconfig -o /boot/grub/grub.cfg

# For BIOS systems
sudo grub-mkconfig -o /boot/grub/grub.cfg

# For UEFI systems
sudo grub-mkconfig -o /boot/EFI/grub/grub.cfg
```

### After Kernel Install

**Update after kernel:**

```bash
# After installing new kernel
sudo grub-mkconfig -o /boot/grub/grub.cfg

# Updates boot menu
```

---

## ⚙️ GRUB Configuration

### Configuration Files

**Edit config:**

```bash
# Main config template
sudo vim /etc/default/grub

# Scripts in /etc/grub.d/
```

### Custom Entries

**Add entries:**

```bash
# Custom entries in
sudo vim /etc/grub.d/40_custom

# Add custom boot entries
```

---

## 🔧 Troubleshooting

### grub-mkconfig Not Found

**Check installation:**

```bash
# Check grub
which grub-mkconfig

# Install if missing
sudo pacman -S grub
```

---

## 📝 Summary

This guide covered grub-mkconfig usage, GRUB configuration generation, and boot menu creation for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Bootloader Configuration](Linux-Bootloader-Configuration)** - Bootloader guide
- **[GRUB Guide](Linux-GRUB-Guide)** - GRUB setup
- **grub-mkconfig Documentation**: `man grub-mkconfig`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

