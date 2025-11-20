# 💾 Linux efibootmgr Guide

Complete beginner-friendly guide to efibootmgr on Linux, covering Arch Linux, CachyOS, and other distributions including EFI boot entry management, UEFI boot configuration, and boot order control.

---

## 📋 Table of Contents

1. [efibootmgr Installation](#efibootmgr-installation)
2. [efibootmgr Basics](#efibootmgr-basics)
3. [Boot Entry Management](#boot-entry-management)
4. [Boot Order](#boot-order)
5. [Troubleshooting](#troubleshooting)

---

## 📦 efibootmgr Installation

### Install efibootmgr

**Arch/CachyOS:**

```bash
# Install efibootmgr
sudo pacman -S efibootmgr
```

**Debian/Ubuntu:**

```bash
sudo apt install efibootmgr
```

**Fedora:**

```bash
sudo dnf install efibootmgr
```

---

## 💾 efibootmgr Basics

### List Boot Entries

**Basic usage:**

```bash
# List EFI boot entries
efibootmgr

# Shows all boot entries
```

### Verbose Output

**Detailed info:**

```bash
# Verbose output
efibootmgr -v

# -v = verbose (detailed information)
```

---

## ➕ Boot Entry Management

### Create Boot Entry

**Add entry:**

```bash
# Create boot entry
sudo efibootmgr -c -d /dev/sda -p 1 -L "Arch Linux" -l '\EFI\arch\vmlinuz-linux' -u 'root=PARTUUID=xxxx rw initrd=\EFI\arch\initramfs-linux.img'

# -c = create
# -d = disk
# -p = partition
# -L = label
# -l = loader
# -u = unicode args
```

### Delete Entry

**Remove entry:**

```bash
# Delete boot entry
sudo efibootmgr -b 0000 -B

# -b = boot number
# -B = delete
```

---

## 🔄 Boot Order

### Set Boot Order

**Change order:**

```bash
# Set boot order
sudo efibootmgr -o 0000,0001,0002

# -o = order (sets boot order)
```

### Next Boot

**Boot once:**

```bash
# Boot from entry once
sudo efibootmgr -n 0000

# -n = next (boots from entry once)
```

---

## 🔧 Troubleshooting

### efibootmgr Not Found

**Check installation:**

```bash
# Check efibootmgr
which efibootmgr

# Install if missing
sudo pacman -S efibootmgr
```

---

## 📝 Summary

This guide covered efibootmgr usage, EFI boot entry management, and boot order control for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Bootloader Configuration](Linux-Bootloader-Configuration)** - Bootloader guide
- **[UEFI and Secure Boot](Arch-Linux-UEFI-Secure-Boot)** - UEFI guide
- **[bootctl Guide](Linux-bootctl-Guide)** - systemd-boot management
- **efibootmgr Documentation**: `man efibootmgr`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

