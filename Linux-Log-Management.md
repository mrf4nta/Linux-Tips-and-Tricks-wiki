# 📋 Linux Log Management Guide

Complete beginner-friendly guide to log management on Linux, covering Arch Linux, CachyOS, and other distributions including systemd journal, journalctl usage, log rotation, log analysis, and log maintenance.

---

## 📋 Table of Contents

1. [systemd Journal](#systemd-journal)
2. [journalctl Usage](#journalctl-usage)
3. [Log Rotation](#log-rotation)
4. [Log Analysis](#log-analysis)
5. [Log Maintenance](#log-maintenance)
6. [Troubleshooting](#troubleshooting)

---

## 📝 systemd Journal

### Journal Location

**Journal files:**

```bash
# Journal location
/var/log/journal/

# User journal
~/.local/share/journal/
```

### Journal Configuration

**Configure journal:**

```bash
# Edit config
sudo vim /etc/systemd/journald.conf
```

**Settings:**

```
[Journal]
Storage=persistent
SystemMaxUse=1G
SystemKeepFree=2G
```

---

## 🔍 journalctl Usage

### View Logs

**Basic commands:**

```bash
# All logs
journalctl

# Recent logs
journalctl -n 50

# Follow logs
journalctl -f

# Boot logs
journalctl -b
```

### Filter Logs

**Filter by:**

```bash
# By service
journalctl -u service-name

# By priority
journalctl -p err

# By time
journalctl --since today
journalctl --since "2024-01-15 10:00" --until "2024-01-15 12:00"
```

**See [Journalctl Troubleshooting](Journalctl-Troubleshooting)** for detailed guide.

---

## 🔄 Log Rotation

### Journal Rotation

**Configure rotation:**

```bash
# Edit journal config
sudo vim /etc/systemd/journald.conf
```

**Settings:**

```
[Journal]
SystemMaxUse=1G
SystemKeepFree=2G
MaxRetentionSec=2weeks
```

### Manual Rotation

**Rotate logs:**

```bash
# Vacuum by time
sudo journalctl --vacuum-time=2weeks

# Vacuum by size
sudo journalctl --vacuum-size=1G
```

---

## 📊 Log Analysis

### Search Logs

**Search in logs:**

```bash
# Search for text
journalctl | grep "error"

# Case insensitive
journalctl | grep -i "error"
```

### Export Logs

**Export logs:**

```bash
# Export to file
journalctl > logs.txt

# Export specific service
journalctl -u service-name > service-logs.txt
```

---

## 🧹 Log Maintenance

### Check Disk Usage

**Check usage:**

```bash
# Check journal size
journalctl --disk-usage

# List boots
journalctl --list-boots
```

### Clean Logs

**Clean old logs:**

```bash
# Vacuum by time
sudo journalctl --vacuum-time=2weeks

# Vacuum by size
sudo journalctl --vacuum-size=1G
```

---

## 🔧 Troubleshooting

### Logs Too Large

**Clean logs:**

```bash
# Check size
journalctl --disk-usage

# Clean
sudo journalctl --vacuum-time=1week
```

### Logs Not Showing

**Check journal:**

```bash
# Check journal status
systemctl status systemd-journald

# Restart journal
sudo systemctl restart systemd-journald
```

---

## 📝 Summary

This guide covered log management for Arch Linux, CachyOS, and other distributions, including journalctl, log rotation, and maintenance.

---

## 🔗 Next Steps

- **[Journalctl Troubleshooting](Journalctl-Troubleshooting)** - journalctl guide
- **[System Monitoring](Linux-System-Monitoring)** - System monitoring
- **ArchWiki Log Management**: https://wiki.archlinux.org/title/Systemd/Journal

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

