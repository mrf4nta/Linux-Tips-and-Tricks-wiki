# 💾 Linux parted Guide

Complete beginner-friendly guide to parted on Linux, covering Arch Linux, CachyOS, and other distributions including disk partitioning, GPT/MBR tables, and advanced partition management.

---

## 📋 Table of Contents

1. [Understanding parted](#understanding-parted)
2. [parted Installation](#parted-installation)
3. [parted Basics](#parted-basics)
4. [Creating Partitions](#creating-partitions)
5. [Managing Partitions](#managing-partitions)
6. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding parted

### What is parted?

**parted** is GNU partition editor.

**Features:**
- **GPT support**: Works with GPT partition tables
- **MBR support**: Works with MBR partition tables
- **Resize**: Can resize partitions
- **Advanced**: More features than fdisk

**Uses:**
- **Create partitions**: Make new partitions
- **Resize partitions**: Change partition size
- **Move partitions**: Relocate partitions
- **Create tables**: Initialize partition tables

---

## 📦 parted Installation

### Install parted

**Arch/CachyOS:**

```bash
# Install parted
sudo pacman -S parted

# Usually pre-installed
```

**Debian/Ubuntu:**

```bash
sudo apt install parted
```

**Fedora:**

```bash
sudo dnf install parted
```

### Launch parted

**Start parted:**

```bash
# Open disk
sudo parted /dev/sda

# Interactive mode
# Type 'help' for commands
```

---

## 🔧 parted Basics

### View Partitions

**List partitions:**

```bash
# In parted
print

# Or command line
sudo parted /dev/sda print
```

### Select Disk

**Choose device:**

```bash
# In parted
select /dev/sda

# Or start with device
sudo parted /dev/sda
```

---

## ✏️ Creating Partitions

### Create Partition Table

**Initialize table:**

```bash
# In parted
mklabel gpt

# Or MBR
mklabel msdos
```

### Create Partition

**New partition:**

```bash
# In parted
mkpart primary ext4 1MiB 10GiB

# Format:
# mkpart [type] [fs-type] [start] [end]
```

---

## 🔧 Managing Partitions

### Resize Partition

**Change size:**

```bash
# In parted
resizepart 1 20GiB

# Resize partition 1 to 20GB
```

### Delete Partition

**Remove:**

```bash
# In parted
rm 1

# Delete partition 1
```

---

## 🔧 Troubleshooting

### parted Errors

**Check disk:**

```bash
# Print partition table
sudo parted /dev/sda print

# Check for errors
sudo parted /dev/sda check
```

---

## 📝 Summary

This guide covered parted usage, partition management, and disk partitioning for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[fdisk Guide](Linux-fdisk-Guide)** - fdisk partitioning
- **[cfdisk Guide](Linux-cfdisk-Guide)** - cfdisk partitioning
- **[Disk Utilities](Linux-Disk-Utilities)** - Disk tools
- **parted Documentation**: `man parted`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

