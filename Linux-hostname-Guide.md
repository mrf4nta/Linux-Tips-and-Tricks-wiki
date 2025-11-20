# 🖥️ Linux hostname Guide

Complete beginner-friendly guide to hostname on Linux, covering Arch Linux, CachyOS, and other distributions including setting hostname, viewing hostname, and system identification.

---

## 📋 Table of Contents

1. [Understanding hostname](#understanding-hostname)
2. [hostname Basics](#hostname-basics)
3. [Setting Hostname](#setting-hostname)
4. [Persistent Hostname](#persistent-hostname)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding hostname

### What is hostname?

**hostname** shows or sets system hostname.

**Uses:**
- **View hostname**: Show current hostname
- **Set hostname**: Change system hostname
- **System identification**: Identify system
- **Network identification**: Identify on network

**Why it matters:**
- **System identity**: System identification
- **Network**: Network identification
- **Services**: Some services use hostname

---

## 🖥️ hostname Basics

### View Hostname

**Basic usage:**

```bash
# View hostname
hostname

# Shows current hostname
```

### FQDN

**Full hostname:**

```bash
# Full qualified domain name
hostname -f

# -f = FQDN
```

---

## ✏️ Setting Hostname

### Set Hostname

**Change hostname:**

```bash
# Set hostname
sudo hostname new-hostname

# Changes hostname (temporary)
```

### Persistent Hostname

**Make permanent:**

```bash
# Edit hostname file
sudo vim /etc/hostname

# Or use hostnamectl
sudo hostnamectl set-hostname new-hostname
```

---

## 💾 Persistent Hostname

### Using hostnamectl

**Modern method:**

```bash
# Set hostname permanently
sudo hostnamectl set-hostname new-hostname

# Persists across reboots
```

### Manual Method

**Edit file:**

```bash
# Edit /etc/hostname
echo "new-hostname" | sudo tee /etc/hostname

# Also update /etc/hosts
```

---

## 🔧 Troubleshooting

### hostname Not Found

**Check installation:**

```bash
# Check hostname
which hostname

# Usually in inetutils
# Install if missing
sudo pacman -S inetutils
```

---

## 📝 Summary

This guide covered hostname usage, hostname management, and system identification for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[hostnamectl Guide](Linux-hostnamectl-Guide)** - Modern hostname tool
- **[System Configuration](Linux-System-Configuration)** - System setup
- **hostname Documentation**: `man hostname`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

