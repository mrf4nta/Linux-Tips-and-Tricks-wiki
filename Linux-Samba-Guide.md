# 📁 Linux Samba Guide

Complete beginner-friendly guide to Samba on Linux, covering Arch Linux, CachyOS, and other distributions including installation, file sharing, and Windows compatibility.

---

## 📋 Table of Contents

1. [Samba Installation](#samba-installation)
2. [Samba Configuration](#samba-configuration)
3. [Share Directories](#share-directories)
4. [Access Shares](#access-shares)
5. [Troubleshooting](#troubleshooting)

---

## 📦 Samba Installation

### Install Samba

**Arch/CachyOS:**

```bash
# Install Samba
sudo pacman -S samba

# Enable service
sudo systemctl enable --now smb nmb
```

**Debian/Ubuntu:**

```bash
sudo apt install samba
sudo systemctl enable smbd nmbd
```

**Fedora:**

```bash
sudo dnf install samba
sudo systemctl enable smb nmb
```

### Verify Installation

**Check Samba:**

```bash
# Check service
systemctl status smb

# Check version
smbclient --version
```

---

## ⚙️ Samba Configuration

### Edit Config

**Configure Samba:**

```bash
# Edit config
sudo vim /etc/samba/smb.conf
```

### Basic Settings

**Common settings:**

```
[global]
workgroup = WORKGROUP
server string = Samba Server
security = user

[share]
path = /srv/samba/share
browsable = yes
writable = yes
valid users = username
```

---

## 📂 Share Directories

### Create Share

**Add share:**

```bash
# Edit smb.conf
sudo vim /etc/samba/smb.conf
```

**Add:**

```
[myshare]
path = /home/user/share
browsable = yes
writable = yes
valid users = user
```

### Set Permissions

**Configure permissions:**

```bash
# Set directory permissions
chmod 755 /home/user/share

# Set ownership
chown user:user /home/user/share
```

---

## 🔐 Access Shares

### Create Samba User

**Add user:**

```bash
# Create Samba user
sudo smbpasswd -a username

# Enable user
sudo smbpasswd -e username
```

### Access from Windows

**Windows access:**

1. **Open** File Explorer
2. **Address bar**: `\\server-ip\share`
3. **Enter** username/password
4. **Access** files

---

## 🔧 Troubleshooting

### Samba Not Working

**Check service:**

```bash
# Check status
systemctl status smb

# Check logs
journalctl -u smb

# Test config
testparm
```

### Permission Issues

**Fix permissions:**

```bash
# Check directory permissions
ls -la /path/to/share

# Set correct permissions
chmod 755 /path/to/share
chown user:user /path/to/share
```

---

## 📝 Summary

This guide covered Samba installation, configuration, and file sharing for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[File Sharing](Linux-File-Sharing)** - File sharing setup
- **[Networking](Linux-Networking)** - Network setup
- **Samba**: https://www.samba.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

