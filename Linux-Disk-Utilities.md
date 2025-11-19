# 💿 Linux Disk Utilities Guide

Complete beginner-friendly guide to disk utilities on Linux, covering Arch Linux, CachyOS, and other distributions including disk partitioning, formatting, disk health checks, and disk management tools.

---

## 📋 Table of Contents

1. [Partitioning Tools](#partitioning-tools)
2. [Formatting Tools](#formatting-tools)
3. [Disk Health](#disk-health)
4. [Disk Cloning](#disk-cloning)
5. [Troubleshooting](#troubleshooting)

---

## 🔧 Partitioning Tools

### fdisk

**Use fdisk:**

```bash
# Install fdisk
sudo pacman -S util-linux

# Partition disk
sudo fdisk /dev/sda

# Commands:
# n - new partition
# d - delete partition
# w - write changes
```

### cfdisk

**Use cfdisk:**

```bash
# Install cfdisk
sudo pacman -S util-linux

# Partition disk
sudo cfdisk /dev/sda
```

### parted

**Use parted:**

```bash
# Install parted
sudo pacman -S parted

# Partition disk
sudo parted /dev/sda
```

### GParted

**Install GParted:**

```bash
# Install GParted
sudo pacman -S gparted

# Launch
sudo gparted
```

---

## 📝 Formatting Tools

### mkfs

**Format partitions:**

```bash
# Format as ext4
sudo mkfs.ext4 /dev/sda1

# Format as btrfs
sudo mkfs.btrfs /dev/sda1

# Format as xfs
sudo mkfs.xfs /dev/sda1
```

---

## 🏥 Disk Health

### SMART

**Check disk health:**

```bash
# Install smartmontools
sudo pacman -S smartmontools

# Check disk
sudo smartctl -a /dev/sda

# Short test
sudo smartctl -t short /dev/sda
```

### badblocks

**Check for bad blocks:**

```bash
# Check bad blocks
sudo badblocks -v /dev/sda
```

---

## 💾 Disk Cloning

### dd

**Clone disk:**

```bash
# Clone disk
sudo dd if=/dev/sda of=/dev/sdb bs=4M status=progress

# Warning: Can destroy data!
```

### Clonezilla

**Use Clonezilla:**

```bash
# Download ISO from clonezilla.org
# Boot from ISO
# Follow wizard
```

---

## 🔧 Troubleshooting

### Disk Not Detected

**Check disk:**

```bash
# List disks
lsblk

# Check kernel messages
dmesg | grep -i disk
```

---

## 📝 Summary

This guide covered disk utilities for Arch Linux, CachyOS, and other distributions, including partitioning, formatting, and disk health.

---

## 🔗 Next Steps

- **[Filesystem Management](Linux-Filesystem-Management)** - Filesystem setup
- **[Backup and Restore](Linux-Backup-and-Restore)** - Backups
- **ArchWiki Disk Utilities**: https://wiki.archlinux.org/title/Partitioning

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

