# 💾 Linux Btrfs Guide

Complete beginner-friendly guide to Btrfs on Linux, covering Arch Linux, CachyOS, and other distributions including installation, subvolumes, snapshots, compression, and Btrfs management.

---

## 📋 Table of Contents

1. [Understanding Btrfs](#understanding-btrfs)
2. [Creating Btrfs](#creating-btrfs)
3. [Subvolumes](#subvolumes)
4. [Snapshots](#snapshots)
5. [Compression](#compression)
6. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Btrfs

### What is Btrfs?

**Btrfs** is modern filesystem with advanced features.

**Features:**
- **Snapshots**: System snapshots
- **Compression**: Built-in compression
- **Copy-on-write**: Efficient storage
- **Subvolumes**: Flexible organization
- **RAID support**: Software RAID

**Benefits:**
- **Snapshots**: Easy system recovery
- **Compression**: Save disk space
- **Flexibility**: Easy to manage

---

## 🔨 Creating Btrfs

### Format Btrfs

**Create filesystem:**

```bash
# Format as Btrfs
sudo mkfs.btrfs /dev/sda1

# With label
sudo mkfs.btrfs -L "MyData" /dev/sda1
```

### Mount Btrfs

**Mount:**

```bash
# Mount
sudo mount /dev/sda1 /mnt/data

# With compression
sudo mount -o compress=zstd /dev/sda1 /mnt/data
```

---

## 📂 Subvolumes

### Create Subvolume

**Create subvolume:**

```bash
# Create subvolume
sudo btrfs subvolume create /mnt/data/subvol1

# List subvolumes
sudo btrfs subvolume list /mnt/data

# Delete subvolume
sudo btrfs subvolume delete /mnt/data/subvol1
```

### Mount Subvolume

**Mount subvolume:**

```bash
# Mount subvolume
sudo mount -o subvol=subvol1 /dev/sda1 /mnt/subvol1
```

---

## 📸 Snapshots

### Create Snapshot

**Manual snapshot:**

```bash
# Create snapshot
sudo btrfs subvolume snapshot / /mnt/snapshots/snapshot-$(date +%Y%m%d)

# List snapshots
sudo btrfs subvolume list /
```

**See [Snapshots](Linux-Snapshots)** for detailed guide.

---

## 🗜️ Compression

### Enable Compression

**Mount with compression:**

```bash
# Mount with zstd compression
sudo mount -o compress=zstd /dev/sda1 /mnt/data

# Or in fstab
UUID=xxxx-xxxx  /mnt/data  btrfs  defaults,compress=zstd  0  2
```

---

## 🔧 Troubleshooting

### Btrfs Issues

**Check filesystem:**

```bash
# Check filesystem
sudo btrfs check /dev/sda1

# Scrub filesystem
sudo btrfs scrub start /mnt/data
```

---

## 📝 Summary

This guide covered Btrfs for Arch Linux, CachyOS, and other distributions, including creation, subvolumes, snapshots, and compression.

---

## 🔗 Next Steps

- **[Snapshots](Linux-Snapshots)** - Snapshot guide
- **[Filesystem Management](Linux-Filesystem-Management)** - Filesystem setup
- **[Backup and Restore](Linux-Backup-and-Restore)** - Backups
- **ArchWiki Btrfs**: https://wiki.archlinux.org/title/Btrfs

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

