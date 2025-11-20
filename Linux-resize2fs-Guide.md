# 📏 Linux resize2fs Guide

Complete beginner-friendly guide to resize2fs on Linux, covering Arch Linux, CachyOS, and other distributions including resizing ext filesystems, expanding partitions, and filesystem expansion.

---

## 📋 Table of Contents

1. [Understanding resize2fs](#understanding-resize2fs)
2. [resize2fs Basics](#resize2fs-basics)
3. [Expanding Filesystems](#expanding-filesystems)
4. [Shrinking Filesystems](#shrinking-filesystems)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding resize2fs

### What is resize2fs?

**resize2fs** resizes ext filesystems.

**Uses:**
- **Resize filesystem**: Change filesystem size
- **Expand filesystem**: Grow filesystem
- **Shrink filesystem**: Reduce filesystem size
- **Partition management**: Manage filesystem size

**Note:** Only works with ext2, ext3, ext4 filesystems.

---

## 📏 resize2fs Basics

### Expand to Full Size

**Basic usage:**

```bash
# Expand to partition size
sudo resize2fs /dev/sda1

# Expands to fill partition
```

### Specific Size

**Set size:**

```bash
# Resize to specific size
sudo resize2fs /dev/sda1 10G

# Resizes to 10GB
```

---

## 📈 Expanding Filesystems

### After Partition Expansion

**Expand after resize:**

```bash
# 1. Expand partition first (using fdisk/parted)
# 2. Then expand filesystem
sudo resize2fs /dev/sda1

# Expands to new partition size
```

### Online Resize

**Resize mounted:**

```bash
# Resize mounted filesystem (ext4)
sudo resize2fs /dev/sda1

# Can resize mounted ext4 (if supported)
```

---

## 📉 Shrinking Filesystems

### Shrink Filesystem

**Reduce size:**

```bash
# Shrink filesystem
sudo resize2fs /dev/sda1 5G

# Shrinks to 5GB
# Must unmount first
```

### Unmount First

**Unmount before shrink:**

```bash
# Unmount first
sudo umount /dev/sda1

# Then shrink
sudo resize2fs /dev/sda1 5G
```

---

## 🔧 Troubleshooting

### Cannot Resize

**Check filesystem:**

```bash
# Check filesystem type
sudo blkid /dev/sda1

# Verify it's ext2/3/4
```

---

## 📝 Summary

This guide covered resize2fs usage, filesystem resizing, and expansion for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[fdisk Guide](Linux-fdisk-Guide)** - Partitioning
- **[tune2fs Guide](Linux-tune2fs-Guide)** - Filesystem tuning
- **[Filesystem Management](Linux-Filesystem-Management)** - Filesystem setup
- **resize2fs Documentation**: `man resize2fs`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

