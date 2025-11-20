# 🔒 Linux chroot Guide

Complete beginner-friendly guide to chroot on Linux, covering Arch Linux, CachyOS, and other distributions including changing root directory, system recovery, and isolated environments.

---

## 📋 Table of Contents

1. [Understanding chroot](#understanding-chroot)
2. [chroot Basics](#chroot-basics)
3. [System Recovery](#system-recovery)
4. [Isolated Environments](#isolated-environments)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding chroot

### What is chroot?

**chroot** changes root directory.

**Uses:**
- **System recovery**: Repair broken systems
- **Isolation**: Create isolated environments
- **Testing**: Test in different environments
- **Security**: Isolate processes

**Warning:** Requires root access and proper setup.

---

## 🔒 chroot Basics

### Change Root

**Basic usage:**

```bash
# Change root directory
sudo chroot /path/to/newroot /bin/bash

# Changes root to new directory
# Runs /bin/bash in new root
```

### Setup Required

**Before chroot:**

```bash
# Mount required filesystems
sudo mount --bind /dev /path/to/newroot/dev
sudo mount --bind /proc /path/to/newroot/proc
sudo mount --bind /sys /path/to/newroot/sys

# Then chroot
sudo chroot /path/to/newroot
```

---

## 🔧 System Recovery

### Recovery chroot

**Repair system:**

```bash
# Boot from live USB
# Mount root partition
sudo mount /dev/sda1 /mnt

# Mount required filesystems
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys

# chroot into system
sudo chroot /mnt
```

---

## 🏠 Isolated Environments

### Create Environment

**Isolated root:**

```bash
# Create chroot environment
sudo mkdir -p /chroot/ubuntu
# Copy system files
# Then chroot
sudo chroot /chroot/ubuntu /bin/bash
```

---

## 🔧 Troubleshooting

### chroot Not Found

**Check installation:**

```bash
# chroot is part of coreutils
# Usually pre-installed

# Check chroot
which chroot
```

---

## 📝 Summary

This guide covered chroot usage, system recovery, and isolated environments for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[System Recovery](Linux-System-Recovery)** - Recovery guide
- **[mount Guide](Linux-mount-Guide)** - Mounting filesystems
- **[Virtualization](Linux-Virtualization)** - Virtual environments
- **chroot Documentation**: `man chroot`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

