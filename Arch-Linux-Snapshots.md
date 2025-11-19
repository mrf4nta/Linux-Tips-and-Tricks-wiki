# 📸 Arch Linux Snapshots Guide

Complete beginner-friendly guide to system snapshots on Arch Linux, including Btrfs snapshots, Timeshift, and snapshot management.

---

## 📋 Table of Contents

1. [Btrfs Snapshots](#btrfs-snapshots)
2. [Timeshift](#timeshift)
3. [Snapshot Management](#snapshot-management)
4. [Restore from Snapshot](#restore-from-snapshot)

---

## 📸 Btrfs Snapshots

### Create Snapshot

**Manual snapshot:**

```bash
# Create snapshot
sudo btrfs subvolume snapshot / /mnt/snapshots/snapshot-$(date +%Y%m%d)

# List snapshots
sudo btrfs subvolume list /
```

### Automatic Snapshots

**Setup automation:**

```bash
# Create script
sudo vim /usr/local/bin/btrfs-snapshot.sh
```

**Script:**

```bash
#!/bin/bash
SNAPSHOT_DIR="/mnt/snapshots"
sudo btrfs subvolume snapshot / "$SNAPSHOT_DIR/$(date +%Y%m%d-%H%M%S)"
```

---

## 🔄 Timeshift

### Install Timeshift

**Install Timeshift:**

```bash
# Install Timeshift
yay -S timeshift

# Launch
sudo timeshift-gtk
```

### Create Snapshot

**Create snapshot:**

```bash
# Create snapshot
sudo timeshift --create

# List snapshots
sudo timeshift --list
```

---

## 📊 Snapshot Management

### List Snapshots

**List all:**

```bash
# Btrfs
sudo btrfs subvolume list /

# Timeshift
sudo timeshift --list
```

### Delete Snapshots

**Remove old:**

```bash
# Btrfs
sudo btrfs subvolume delete /mnt/snapshots/old-snapshot

# Timeshift
sudo timeshift --delete --snapshot 'snapshot-name'
```

---

## 🔄 Restore from Snapshot

### Restore Btrfs

**Restore:**

```bash
# Boot from live USB
# Mount root
# Delete corrupted subvolume
# Restore from snapshot
sudo btrfs subvolume snapshot /mnt/snapshots/snapshot-20240115 /mnt/restored
```

### Restore Timeshift

**Restore:**

```bash
# Boot from live USB
# Launch Timeshift
# Select snapshot
# Restore
```

---

## 📝 Summary

This guide covered Btrfs snapshots, Timeshift, snapshot management, and restoration.

---

## 🔗 Next Steps

- **[Arch Linux Btrfs Guide](Arch-Linux-BTRFS-Guide)** - Btrfs
- **[Arch Linux Backup and Restore](Arch-Linux-Backup-and-Restore)** - Backups
- **ArchWiki Snapshots**: https://wiki.archlinux.org/title/Snapper

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

