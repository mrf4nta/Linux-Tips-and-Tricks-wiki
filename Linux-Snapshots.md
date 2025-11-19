# 📸 Linux Snapshots Guide

Complete beginner-friendly guide to system snapshots on Linux, covering Arch Linux, CachyOS, and other distributions including Btrfs snapshots, Timeshift, and snapshot management.

---

## 📋 Table of Contents

1. [Btrfs Snapshots](#btrfs-snapshots)
2. [Timeshift](#timeshift)
3. [Snapshot Management](#snapshot-management)
4. [Restore from Snapshot](#restore-from-snapshot)
5. [Troubleshooting](#troubleshooting)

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

**Make executable:**

```bash
sudo chmod +x /usr/local/bin/btrfs-snapshot.sh
```

**Add to cron:**

```bash
# Edit crontab
sudo crontab -e

# Daily snapshot
0 2 * * * /usr/local/bin/btrfs-snapshot.sh
```

---

## 🔄 Timeshift

### Install Timeshift

**Install Timeshift:**

```bash
# Arch/CachyOS
yay -S timeshift

# Debian/Ubuntu
sudo apt install timeshift

# Fedora
sudo dnf install timeshift
```

### Create Snapshot

**Create snapshot:**

```bash
# Create snapshot
sudo timeshift --create

# List snapshots
sudo timeshift --list
```

### GUI

**Launch GUI:**

```bash
# Launch GUI
sudo timeshift-gtk
```

---

## 📊 Snapshot Management

### List Snapshots

**List all snapshots:**

```bash
# Btrfs
sudo btrfs subvolume list /

# Timeshift
sudo timeshift --list
```

### Delete Snapshot

**Remove snapshot:**

```bash
# Btrfs
sudo btrfs subvolume delete /mnt/snapshots/snapshot-name

# Timeshift
sudo timeshift --delete --snapshot snapshot-name
```

---

## 🔄 Restore from Snapshot

### Restore Btrfs Snapshot

**Restore:**

```bash
# Boot from live USB
# Mount root
# Restore snapshot
sudo btrfs subvolume snapshot /mnt/snapshots/snapshot-name /mnt/restored
```

### Restore Timeshift Snapshot

**Restore:**

```bash
# Boot from live USB
# Launch Timeshift
# Select snapshot
# Restore
```

---

## 🔧 Troubleshooting

### Snapshot Issues

**Check snapshots:**

```bash
# List snapshots
sudo btrfs subvolume list /

# Check space
sudo btrfs filesystem df /mnt/snapshots
```

---

## 📝 Summary

This guide covered snapshots for Arch Linux, CachyOS, and other distributions, including Btrfs snapshots, Timeshift, and restoration.

---

## 🔗 Next Steps

- **[Btrfs Guide](Linux-BTRFS-Guide)** - Btrfs setup
- **[Backup and Restore](Linux-Backup-and-Restore)** - Backups
- **[System Recovery](Linux-System-Recovery)** - System recovery
- **ArchWiki Snapshots**: https://wiki.archlinux.org/title/Btrfs#Snapshots

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

