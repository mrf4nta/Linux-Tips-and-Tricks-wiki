# 🕐 Linux timedatectl Guide

Complete beginner-friendly guide to timedatectl on Linux, covering Arch Linux, CachyOS, and other distributions including time management, timezone configuration, and system time control.

---

## 📋 Table of Contents

1. [Understanding timedatectl](#understanding-timedatectl)
2. [timedatectl Basics](#timedatectl-basics)
3. [Time Management](#time-management)
4. [Timezone Configuration](#timezone-configuration)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding timedatectl

### What is timedatectl?

**timedatectl** controls system time and date (systemd).

**Uses:**
- **View time**: Show system time information
- **Set timezone**: Configure timezone
- **Time synchronization**: Control NTP
- **System time**: Manage system time

**Why it matters:**
- **Time management**: Manage system time
- **Timezone**: Configure timezone
- **NTP control**: Control time synchronization

---

## 🕐 timedatectl Basics

### View Status

**Basic usage:**

```bash
# View time status
timedatectl

# Shows time information
```

### Time Information

**Complete info:**

```bash
# All time information
timedatectl status

# Shows:
# - Local time
# - Universal time
# - RTC time
# - Time zone
# - NTP sync
```

---

## ⏰ Time Management

### Set Time

**Set system time:**

```bash
# Set time
sudo timedatectl set-time "2024-01-15 10:30:00"

# Sets system time
```

### Enable NTP

**Time synchronization:**

```bash
# Enable NTP
sudo timedatectl set-ntp true

# Enables automatic time sync
```

---

## 🌍 Timezone Configuration

### Set Timezone

**Change timezone:**

```bash
# Set timezone
sudo timedatectl set-timezone America/New_York

# Changes timezone
```

### List Timezones

**Available timezones:**

```bash
# List timezones
timedatectl list-timezones

# Shows all available timezones
```

---

## 🔧 Troubleshooting

### timedatectl Not Found

**Check systemd:**

```bash
# timedatectl is part of systemd
# Usually pre-installed on systemd systems

# Check systemd
systemctl --version
```

---

## 📝 Summary

This guide covered timedatectl usage, time management, and timezone configuration for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Time Synchronization](Linux-Time-Synchronization)** - Time sync guide
- **[System Configuration](Linux-System-Configuration)** - System setup
- **timedatectl Documentation**: `man timedatectl`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

