# 📦 Linux rsync Guide

Complete beginner-friendly guide to rsync on Linux, covering Arch Linux, CachyOS, and other distributions including installation, file synchronization, and backup operations.

---

## 📋 Table of Contents

1. [rsync Installation](#rsync-installation)
2. [Basic Usage](#basic-usage)
3. [Advanced Options](#advanced-options)
4. [Remote Synchronization](#remote-synchronization)
5. [Troubleshooting](#troubleshooting)

---

## 📦 rsync Installation

### Install rsync

**Arch/CachyOS:**

```bash
# Install rsync
sudo pacman -S rsync

# Usually pre-installed
```

**Debian/Ubuntu:**

```bash
sudo apt install rsync
```

**Fedora:**

```bash
sudo dnf install rsync
```

### Verify Installation

**Check rsync:**

```bash
# Check version
rsync --version
```

---

## 📝 Basic Usage

### Copy Files

**Basic copy:**

```bash
# Copy files
rsync -av source/ destination/

# Options:
# -a: Archive mode (preserves permissions, timestamps)
# -v: Verbose
```

### Sync Directories

**Synchronize:**

```bash
# Sync directories
rsync -av /source/ /destination/

# Trailing slash matters:
# source/ = contents of source
# source = source directory itself
```

---

## ⚡ Advanced Options

### Delete Extra Files

**Mirror destination:**

```bash
# Delete files in destination not in source
rsync -av --delete source/ destination/
```

### Exclude Files

**Exclude patterns:**

```bash
# Exclude files
rsync -av --exclude '*.log' source/ destination/

# Exclude multiple
rsync -av --exclude '*.log' --exclude '*.tmp' source/ destination/
```

### Progress

**Show progress:**

```bash
# Show progress
rsync -av --progress source/ destination/

# Human-readable
rsync -avh source/ destination/
```

---

## 🌐 Remote Synchronization

### Remote Sync

**Sync to remote:**

```bash
# Sync to remote server
rsync -av source/ user@remote-server:/destination/

# Sync from remote
rsync -av user@remote-server:/source/ destination/
```

### SSH Options

**SSH configuration:**

```bash
# Use SSH
rsync -av -e ssh source/ user@remote:/dest/

# SSH options
rsync -av -e "ssh -p 2222" source/ user@remote:/dest/
```

---

## 🔧 Troubleshooting

### Permission Errors

**Fix permissions:**

```bash
# Use sudo if needed
sudo rsync -av source/ destination/

# Or preserve ownership
rsync -av --no-owner --no-group source/ destination/
```

### Connection Issues

**Check SSH:**

```bash
# Test SSH connection
ssh user@remote-server

# Check rsync
rsync --version
```

---

## 📝 Summary

This guide covered rsync installation, file synchronization, and remote backup for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Backup and Restore](Linux-Backup-and-Restore)** - Backup strategies
- **[SSH Configuration](Linux-SSH-Configuration)** - SSH setup
- **rsync Documentation**: https://rsync.samba.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

