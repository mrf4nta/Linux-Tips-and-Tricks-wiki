# 🆔 Linux blkid Guide

Complete beginner-friendly guide to blkid on Linux, covering Arch Linux, CachyOS, and other distributions including block device identification, UUID lookup, and filesystem information.

---

## 📋 Table of Contents

1. [Understanding blkid](#understanding-blkid)
2. [blkid Basics](#blkid-basics)
3. [Device Information](#device-information)
4. [UUID and Labels](#uuid-and-labels)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding blkid

### What is blkid?

**blkid** prints block device attributes.

**Uses:**
- **Device info**: Get block device information
- **UUID lookup**: Find device UUIDs
- **Filesystem info**: Get filesystem details
- **Device identification**: Identify devices

**Why it matters:**
- **Device identification**: Identify devices
- **UUID lookup**: Find UUIDs for fstab
- **Filesystem info**: Get filesystem details

---

## 🆔 blkid Basics

### List All Devices

**Basic usage:**

```bash
# List all block devices
sudo blkid

# Shows all devices with info
```

### Specific Device

**Device info:**

```bash
# Specific device
sudo blkid /dev/sda1

# Shows device information
```

---

## 📊 Device Information

### UUID Only

**Get UUID:**

```bash
# UUID only
sudo blkid -s UUID /dev/sda1

# -s = show (specific field)
```

### Label Only

**Get label:**

```bash
# Label only
sudo blkid -s LABEL /dev/sda1

# Shows filesystem label
```

---

## 🏷️ UUID and Labels

### All Fields

**Complete info:**

```bash
# All information
sudo blkid /dev/sda1

# Shows:
# UUID, LABEL, TYPE, PARTUUID, etc.
```

### Export Format

**Script-friendly:**

```bash
# Export format
sudo blkid -p /dev/sda1

# -p = probe (re-reads device)
```

---

## 🔧 Troubleshooting

### blkid Not Found

**Check installation:**

```bash
# Check blkid
which blkid

# Usually in util-linux
# Install if missing
sudo pacman -S util-linux
```

---

## 📝 Summary

This guide covered blkid usage, device identification, and filesystem information for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[lsblk Guide](Linux-lsblk-Guide)** - List block devices
- **[mount Guide](Linux-mount-Guide)** - Mounting devices
- **[Filesystem Management](Linux-Filesystem-Management)** - Filesystem setup
- **blkid Documentation**: `man blkid`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

