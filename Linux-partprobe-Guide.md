# 🔄 Linux partprobe Guide

Complete beginner-friendly guide to partprobe on Linux, covering Arch Linux, CachyOS, and other distributions including updating partition table, reloading partitions, and partition management.

---

## 📋 Table of Contents

1. [Understanding partprobe](#understanding-partprobe)
2. [partprobe Basics](#partprobe-basics)
3. [Updating Partitions](#updating-partitions)
4. [Reloading Partitions](#reloading-partitions)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding partprobe

### What is partprobe?

**partprobe** informs kernel of partition changes.

**Uses:**
- **Update partitions**: Update partition table
- **Reload partitions**: Reload partition info
- **Partition changes**: Apply partition changes
- **System update**: Update system partition info

**Why it matters:**
- **Partition updates**: Apply partition changes
- **System sync**: Sync partition table
- **Avoid reboot**: Apply changes without reboot

---

## 🔄 partprobe Basics

### Update Partitions

**Basic usage:**

```bash
# Update partition table
sudo partprobe /dev/sda

# Reloads partition table for device
```

### All Devices

**Update all:**

```bash
# Update all devices
sudo partprobe

# Reloads all partition tables
```

---

## 📊 Updating Partitions

### Specific Partition

**Single partition:**

```bash
# Update specific partition
sudo partprobe /dev/sda1

# Reloads partition info
```

### Verbose Mode

**Show actions:**

```bash
# Verbose mode
sudo partprobe -s /dev/sda

# -s = summary (shows summary)
```

---

## 🔄 Reloading Partitions

### After fdisk

**After partitioning:**

```bash
# After using fdisk
sudo fdisk /dev/sda
# Make changes, write (w)

# Then update
sudo partprobe /dev/sda
```

### Without Reboot

**Apply changes:**

```bash
# Apply partition changes
sudo partprobe /dev/sda

# No reboot needed
```

---

## 🔧 Troubleshooting

### partprobe Not Found

**Check installation:**

```bash
# Check partprobe
which partprobe

# Usually in parted
# Install if missing
sudo pacman -S parted
```

---

## 📝 Summary

This guide covered partprobe usage, partition updates, and partition management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[fdisk Guide](Linux-fdisk-Guide)** - Partitioning
- **[lsblk Guide](Linux-lsblk-Guide)** - List devices
- **[Filesystem Management](Linux-Filesystem-Management)** - Filesystem setup
- **partprobe Documentation**: `man partprobe`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

