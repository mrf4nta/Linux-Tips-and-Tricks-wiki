# 📁 Linux NFS Guide

Complete beginner-friendly guide to NFS on Linux, covering Arch Linux, CachyOS, and other distributions including installation, configuration, and network file sharing.

---

## 📋 Table of Contents

1. [NFS Installation](#nfs-installation)
2. [NFS Server Setup](#nfs-server-setup)
3. [NFS Client Setup](#nfs-client-setup)
4. [Mounting NFS](#mounting-nfs)
5. [Troubleshooting](#troubleshooting)

---

## 📦 NFS Installation

### Install NFS Server

**Arch/CachyOS:**

```bash
# Install NFS server
sudo pacman -S nfs-utils

# Enable services
sudo systemctl enable --now nfs-server
```

**Debian/Ubuntu:**

```bash
sudo apt install nfs-kernel-server
```

**Fedora:**

```bash
sudo dnf install nfs-utils
```

### Install NFS Client

**Client:**

```bash
# Install NFS client
sudo pacman -S nfs-utils

# Enable service
sudo systemctl enable --now rpcbind
```

---

## 🖥️ NFS Server Setup

### Configure Exports

**Edit exports:**

```bash
# Edit exports file
sudo vim /etc/exports
```

**Add:**

```
/srv/nfs/share 192.168.1.0/24(rw,sync,no_subtree_check)
```

### Export Shares

**Export shares:**

```bash
# Export shares
sudo exportfs -ra

# List exports
exportfs -v
```

---

## 💻 NFS Client Setup

### Mount NFS

**Mount share:**

```bash
# Mount NFS
sudo mount -t nfs server:/srv/nfs/share /mnt/nfs

# Or using mount command
sudo mount server:/srv/nfs/share /mnt/nfs
```

### Auto-mount

**fstab entry:**

```bash
# Edit fstab
sudo vim /etc/fstab
```

**Add:**

```
server:/srv/nfs/share  /mnt/nfs  nfs  defaults  0  0
```

---

## 🔧 Troubleshooting

### NFS Not Working

**Check service:**

```bash
# Check server
systemctl status nfs-server

# Check exports
exportfs -v

# Check client
showmount -e server
```

### Mount Errors

**Check connection:**

```bash
# Test connection
ping server

# Check NFS
rpcinfo -p server
```

---

## 📝 Summary

This guide covered NFS installation, server/client setup, and mounting for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[File Sharing](Linux-File-Sharing)** - File sharing setup
- **[Networking](Linux-Networking)** - Network setup
- **NFS Documentation**: `man exports`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

