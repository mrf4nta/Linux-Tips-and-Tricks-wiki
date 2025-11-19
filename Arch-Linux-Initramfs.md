# 🔄 Arch Linux Initramfs Guide

Complete beginner-friendly guide to initramfs on Arch Linux, including configuration, regeneration, and troubleshooting.

---

## 📋 Table of Contents

1. [Understanding Initramfs](#understanding-initramfs)
2. [Configuring Initramfs](#configuring-initramfs)
3. [Regenerating Initramfs](#regenerating-initramfs)
4. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Initramfs

### What is Initramfs?

**Initramfs** is initial RAM filesystem loaded before root filesystem.

**Purpose:**
- Load kernel modules
- Mount root filesystem
- Start init system

---

## ⚙️ Configuring Initramfs

### mkinitcpio Configuration

**Edit config:**

```bash
# Edit config
sudo vim /etc/mkinitcpio.conf
```

**Common hooks:**

```
HOOKS=(base udev autodetect modconf kms keyboard keymap consolefont block filesystems fsck)
```

### Add Hooks

**For encryption:**

```
HOOKS=(base udev ... encrypt ... filesystems)
```

**For LVM:**

```
HOOKS=(base udev ... lvm2 ... filesystems)
```

---

## 🔄 Regenerating Initramfs

### Regenerate

**Regenerate all:**

```bash
# Regenerate for all kernels
sudo mkinitcpio -P

# For specific kernel
sudo mkinitcpio -p linux
```

### After Changes

**Regenerate after:**

- Kernel updates
- Hook changes
- Module changes

---

## 🔧 Troubleshooting

### Boot Issues

**Check initramfs:**

```bash
# List images
ls -lh /boot/initramfs-*

# Check config
cat /etc/mkinitcpio.conf
```

### Rebuild

**Force rebuild:**

```bash
# Force rebuild
sudo mkinitcpio -P -v
```

---

## 📝 Summary

This guide covered initramfs configuration, regeneration, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Kernel Management](Arch-Linux-Kernel-Management)** - Kernel
- **[Arch Linux Bootloader Configuration](Arch-Linux-Bootloader-Configuration)** - Bootloader
- **ArchWiki mkinitcpio**: https://wiki.archlinux.org/title/Mkinitcpio

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

