# ⏰ Linux Time Synchronization Guide

Complete beginner-friendly guide to time synchronization on Linux, covering Arch Linux, CachyOS, and other distributions including NTP, systemd-timesyncd, and timezone configuration.

---

## 📋 Table of Contents

1. [Understanding Time Synchronization](#understanding-time-synchronization)
2. [Timezone Configuration](#timezone-configuration)
3. [systemd-timesyncd](#systemd-timesyncd)
4. [NTP Configuration](#ntp-configuration)
5. [Hardware Clock](#hardware-clock)
6. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Time Synchronization

### What is Time Synchronization?

**Time synchronization** keeps system time accurate.

**What it does:**
- **Accurate time**: Keeps time correct
- **Network sync**: Syncs with time servers
- **Timezone**: Handles timezones
- **Consistency**: Consistent time across network

**Why it matters:**
- **Security**: Certificates require accurate time
- **Logs**: Accurate timestamps
- **Scheduling**: Cron jobs, etc.
- **Network**: Network protocols need accurate time

---

## 🌍 Timezone Configuration

### Set Timezone

**List timezones:**

```bash
# List available timezones
timedatectl list-timezones
```

**Set timezone:**

```bash
# Set timezone
sudo timedatectl set-timezone America/New_York

# Or
sudo timedatectl set-timezone Europe/London
```

**Check timezone:**

```bash
# Check time and timezone
timedatectl
```

---

## ⏱️ systemd-timesyncd

### Enable timesyncd

**Enable service:**

```bash
# Enable timesyncd
sudo systemctl enable systemd-timesyncd
sudo systemctl start systemd-timesyncd

# Check status
timedatectl status
```

### Configure timesyncd

**Edit config:**

```bash
# Edit config
sudo vim /etc/systemd/timesyncd.conf
```

**Example:**

```
[Time]
NTP=0.arch.pool.ntp.org 1.arch.pool.ntp.org
FallbackNTP=0.pool.ntp.org 1.pool.ntp.org
```

**Restart service:**

```bash
sudo systemctl restart systemd-timesyncd
```

---

## 🌐 NTP Configuration

### Install NTP

**Install NTP:**

```bash
# Arch/CachyOS
sudo pacman -S ntp

# Debian/Ubuntu
sudo apt install ntp

# Fedora
sudo dnf install ntp
```

### Enable NTP

**Enable service:**

```bash
# Enable service
sudo systemctl enable ntpd
sudo systemctl start ntpd

# Check status
systemctl status ntpd
```

### Configure NTP

**Edit config:**

```bash
# Edit config
sudo vim /etc/ntp.conf
```

**Add servers:**

```
server 0.arch.pool.ntp.org
server 1.arch.pool.ntp.org
server 2.arch.pool.ntp.org
server 3.arch.pool.ntp.org
```

**Restart:**

```bash
sudo systemctl restart ntpd
```

---

## 🕐 Hardware Clock

### Check Hardware Clock

**Check clock:**

```bash
# Check hardware clock
sudo hwclock --show

# Check system clock
date
```

### Sync Hardware Clock

**Sync to system:**

```bash
# Sync hardware clock to system
sudo hwclock --systohc

# Sync system to hardware clock
sudo hwclock --hctosys
```

### Set Hardware Clock

**Set clock:**

```bash
# Set hardware clock
sudo hwclock --set --date "2024-01-15 10:00:00"
```

---

## 🔧 Troubleshooting

### Time Not Syncing

**Check sync status:**

```bash
# Check timesyncd
timedatectl status

# Check NTP
ntpq -p
```

### Wrong Timezone

**Set timezone:**

```bash
# List timezones
timedatectl list-timezones

# Set timezone
sudo timedatectl set-timezone Your/Timezone
```

---

## 📝 Summary

This guide covered time synchronization for Arch Linux, CachyOS, and other distributions, including timezone configuration, systemd-timesyncd, NTP, and hardware clock.

---

## 🔗 Next Steps

- **[Locale and Language](Linux-Locale-and-Language)** - Locale setup
- **[System Configuration](Linux-System-Configuration)** - System setup
- **ArchWiki Time**: https://wiki.archlinux.org/title/System_time

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

