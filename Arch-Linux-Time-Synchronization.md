# ⏰ Arch Linux Time Synchronization Guide

Complete beginner-friendly guide to time synchronization on Arch Linux, including NTP, systemd-timesyncd, and timezone configuration.

---

## 📋 Table of Contents

1. [systemd-timesyncd](#systemd-timesyncd)
2. [NTP Configuration](#ntp-configuration)
3. [Time Zone](#time-zone)
4. [Hardware Clock](#hardware-clock)
5. [Troubleshooting](#troubleshooting)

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

---

## 🌐 NTP Configuration

### Install NTP

**Install NTP:**

```bash
# Install NTP
sudo pacman -S ntp

# Enable service
sudo systemctl enable ntpd
sudo systemctl start ntpd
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
```

---

## 🕐 Time Zone

### Set Time Zone

**Configure timezone:**

```bash
# List timezones
timedatectl list-timezones

# Set timezone
sudo timedatectl set-timezone America/New_York

# Check
timedatectl
```

---

## 🕰️ Hardware Clock

### Configure RTC

**Set hardware clock:**

```bash
# Set to UTC
sudo timedatectl set-local-rtc 0

# Set to local time
sudo timedatectl set-local-rtc 1

# Sync
sudo hwclock --systohc
```

---

## 🔧 Troubleshooting

### Time Not Syncing

**Check service:**

```bash
# Check timesyncd
systemctl status systemd-timesyncd

# Check NTP
systemctl status ntpd

# Restart
sudo systemctl restart systemd-timesyncd
```

### Wrong Time

**Sync time:**

```bash
# Force sync
sudo timedatectl set-ntp true

# Or
sudo ntpdate -s time.nist.gov
```

---

## 📝 Summary

This guide covered time synchronization, NTP, timezone, and hardware clock configuration.

---

## 🔗 Next Steps

- **[Arch Linux System Configuration](Arch-Linux-System-Configuration)** - System setup
- **[Arch Linux Installation Guide](Arch-Linux-Installation-Guide)** - Installation
- **ArchWiki Time**: https://wiki.archlinux.org/title/System_time

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

