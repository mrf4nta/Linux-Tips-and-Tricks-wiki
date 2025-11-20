# 💿 Linux lsblk Guide

Complete beginner-friendly guide to lsblk on Linux, covering Arch Linux, CachyOS, and other distributions including listing block devices, device information, and disk management.

---

## 📋 Table of Contents

1. [Understanding lsblk](#understanding-lsblk)
2. [lsblk Basics](#lsblk-basics)
3. [lsblk Options](#lsblk-options)
4. [Device Information](#device-information)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding lsblk

### What is lsblk?

**lsblk** lists block devices.

**Uses:**
- **List disks**: See all storage devices
- **Device info**: Get device details
- **Partition info**: View partitions
- **Mount info**: See mount points

**Why it matters:**
- **Disk management**: Identify devices
- **Partitioning**: Plan disk layout
- **Troubleshooting**: Diagnose disk issues

---

## 💿 lsblk Basics

### List Devices

**Basic usage:**

```bash
# List all block devices
lsblk

# Tree format (default)
lsblk
```

### Output Format

**Columns:**
- **NAME**: Device name
- **MAJ:MIN**: Major/minor numbers
- **RM**: Removable
- **SIZE**: Device size
- **RO**: Read-only
- **TYPE**: Device type
- **MOUNTPOINT**: Mount point

---

## ⚙️ lsblk Options

### Output Formats

**Different formats:**

```bash
# List format
lsblk -l

# JSON format
lsblk -J

# Raw format
lsblk -r
```

### Filter Devices

**Filter output:**

```bash
# Show only disks
lsblk -d

# Show specific device
lsblk /dev/sda

# Exclude devices
lsblk -e 7
```

---

## 📊 Device Information

### Detailed Information

**More details:**

```bash
# Show filesystem info
lsblk -f

# Show model and serial
lsblk -o NAME,SIZE,MODEL,SERIAL

# Show all columns
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,FSTYPE,UUID
```

### Tree View

**Hierarchical view:**

```bash
# Tree format
lsblk

# ASCII tree
lsblk -a
```

---

## 🔧 Troubleshooting

### Device Not Showing

**Check system:**

```bash
# List all devices
lsblk -a

# Check /dev
ls -la /dev/sd*

# Check dmesg
dmesg | grep -i disk
```

---

## 📝 Summary

This guide covered lsblk usage, device listing, and disk information for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Disk Utilities](Linux-Disk-Utilities)** - Disk tools
- **[Filesystem Management](Linux-Filesystem-Management)** - Filesystem setup
- **[mount Guide](Linux-mount-Guide)** - Mounting devices
- **lsblk Documentation**: `man lsblk`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

