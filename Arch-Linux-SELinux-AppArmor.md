# 🔒 Arch Linux SELinux and AppArmor Guide

Complete beginner-friendly guide to mandatory access control on Arch Linux, including SELinux and AppArmor configuration.

---

## 📋 Table of Contents

1. [AppArmor Setup](#apparmor-setup)
2. [SELinux Setup](#selinux-setup)
3. [Configuration](#configuration)
4. [Troubleshooting](#troubleshooting)

---

## 🛡️ AppArmor Setup

### Install AppArmor

**Install AppArmor:**

```bash
# Install AppArmor
sudo pacman -S apparmor

# Enable kernel module
sudo systemctl enable apparmor
sudo systemctl start apparmor
```

### AppArmor Status

**Check status:**

```bash
# Check status
sudo aa-status

# List profiles
sudo aa-status --enforced
```

---

## 🔐 SELinux Setup

### Install SELinux

**Install SELinux:**

```bash
# Install SELinux
sudo pacman -S selinux-utils selinux-python

# Note: SELinux requires kernel support
# Usually not enabled by default on Arch
```

---

## ⚙️ Configuration

### AppArmor Profiles

**Manage profiles:**

```bash
# List profiles
sudo aa-status

# Enable profile
sudo aa-enforce /etc/apparmor.d/profile-name

# Disable profile
sudo aa-disable /etc/apparmor.d/profile-name
```

---

## 🔧 Troubleshooting

### AppArmor Issues

**Check logs:**

```bash
# Check AppArmor logs
sudo dmesg | grep apparmor

# Check audit logs
sudo journalctl | grep apparmor
```

---

## 📝 Summary

This guide covered AppArmor, SELinux setup, configuration, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Security Configuration](Arch-Linux-Security-Configuration)** - Security
- **[Arch Linux System Hardening](Arch-Linux-System-Hardening)** - Hardening
- **ArchWiki AppArmor**: https://wiki.archlinux.org/title/AppArmor

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

