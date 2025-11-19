# ⚙️ Linux System Configuration Guide

Complete beginner-friendly guide to configuring Linux system settings, covering Arch Linux, CachyOS, and other distributions including systemd, services, user management, system information, time, locale, and hostname.

---

## 📋 Table of Contents

1. [Systemd Basics](#systemd-basics)
2. [Service Management](#service-management)
3. [User Management](#user-management)
4. [System Information](#system-information)
5. [Time and Locale](#time-and-locale)
6. [Hostname Configuration](#hostname-configuration)
7. [System Maintenance](#system-maintenance)

---

## 🎯 Systemd Basics

### What is Systemd?

**systemd** is the init system and service manager.

**Functions:**
- Manages services
- Handles boot process
- Controls system resources
- Manages users and sessions

### Systemd Components

**Main components:**

- **systemd**: Core system manager
- **systemctl**: Service control
- **journalctl**: Log viewing
- **systemd-analyze**: Boot analysis

---

## 🔧 Service Management

### Enable Service

**Start service at boot:**

```bash
# Enable service
sudo systemctl enable service-name

# Enable and start
sudo systemctl enable --now service-name
```

**Example:**

```bash
# Enable NetworkManager
sudo systemctl enable --now NetworkManager
```

### Start/Stop Service

**Control services:**

```bash
# Start service
sudo systemctl start service-name

# Stop service
sudo systemctl stop service-name

# Restart service
sudo systemctl restart service-name

# Reload service (if supported)
sudo systemctl reload service-name
```

### Service Status

**Check service status:**

```bash
# Check status
systemctl status service-name

# Check if running
systemctl is-active service-name

# Check if enabled
systemctl is-enabled service-name
```

**See [Systemctl Troubleshooting](Systemctl-Troubleshooting)** for detailed guide.

---

## 👤 User Management

### Create User

**Add user:**

```bash
# Create user
sudo useradd -m -G wheel username

# Set password
sudo passwd username
```

### Sudo Configuration

**Configure sudo:**

```bash
# Edit sudoers
sudo visudo

# Ensure wheel group has sudo
%wheel ALL=(ALL) ALL
```

**See [User and Groups](Linux-User-Groups)** for detailed guide.

---

## ℹ️ System Information

### System Info

**Check system:**

```bash
# System information
uname -a

# Kernel version
uname -r

# Hostname
hostname

# Uptime
uptime
```

### Hardware Info

**Check hardware:**

```bash
# CPU info
lscpu

# Memory info
free -h

# Disk info
df -h
```

---

## ⏰ Time and Locale

### Time Configuration

**Set timezone:**

```bash
# List timezones
timedatectl list-timezones

# Set timezone
sudo timedatectl set-timezone America/New_York
```

**See [Time Synchronization](Linux-Time-Synchronization)** for detailed guide.

### Locale Configuration

**Set locale:**

```bash
# Generate locale
sudo locale-gen

# Set locale
sudo localectl set-locale LANG=en_US.UTF-8
```

**See [Locale and Language](Linux-Locale-and-Language)** for detailed guide.

---

## 🏷️ Hostname Configuration

### Set Hostname

**Change hostname:**

```bash
# Set hostname
sudo hostnamectl set-hostname new-hostname

# Check hostname
hostnamectl
```

---

## 🔧 System Maintenance

### System Updates

**Update system:**

```bash
# Arch/CachyOS
sudo pacman -Syu

# Debian/Ubuntu
sudo apt update && sudo apt upgrade

# Fedora
sudo dnf update
```

### System Cleanup

**Clean packages:**

```bash
# Clean cache
sudo pacman -Sc

# Remove orphans
sudo pacman -Rns $(pacman -Qdtq)
```

---

## 📝 Summary

This guide covered system configuration for Arch Linux, CachyOS, and other distributions, including systemd, services, user management, and system maintenance.

---

## 🔗 Next Steps

- **[Systemctl Troubleshooting](Systemctl-Troubleshooting)** - Service management
- **[User and Groups](Linux-User-Groups)** - User management
- **[Time Synchronization](Linux-Time-Synchronization)** - Time setup
- **[Locale and Language](Linux-Locale-and-Language)** - Locale setup
- **ArchWiki systemd**: https://wiki.archlinux.org/title/Systemd

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

