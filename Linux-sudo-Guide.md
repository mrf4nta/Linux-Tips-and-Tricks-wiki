# 🔐 Linux sudo Guide

Complete beginner-friendly guide to sudo on Linux, covering Arch Linux, CachyOS, and other distributions including sudo configuration, user permissions, and security settings.

---

## 📋 Table of Contents

1. [Understanding sudo](#understanding-sudo)
2. [sudo Installation](#sudo-installation)
3. [Basic sudo Usage](#basic-sudo-usage)
4. [sudo Configuration](#sudo-configuration)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding sudo

### What is sudo?

**sudo** allows users to run commands as another user (usually root).

**Benefits:**
- **Security**: No need for root password
- **Audit trail**: Logs all sudo commands
- **Granular control**: Fine-grained permissions
- **Safety**: Prevents accidental damage

**Why use sudo:**
- **Best practice**: Safer than su
- **Accountability**: Track who did what
- **Flexibility**: Configure per-user permissions

---

## 📦 sudo Installation

### Install sudo

**Arch/CachyOS:**

```bash
# Install sudo
sudo pacman -S sudo

# Usually pre-installed
```

**Debian/Ubuntu:**

```bash
sudo apt install sudo
```

**Fedora:**

```bash
sudo dnf install sudo
```

### Verify Installation

**Check sudo:**

```bash
# Check version
sudo --version

# Check if user in sudoers
sudo -l
```

---

## 🔧 Basic sudo Usage

### Run Command as Root

**Basic usage:**

```bash
# Run command as root
sudo command

# Example
sudo pacman -S package-name
```

### Switch to Root

**Become root:**

```bash
# Switch to root shell
sudo su

# Or
sudo -i
```

### Run as Another User

**Different user:**

```bash
# Run as specific user
sudo -u username command

# Example
sudo -u www-data ls /var/www
```

---

## ⚙️ sudo Configuration

### Edit sudoers

**Configure sudo:**

```bash
# Edit sudoers (safe)
sudo visudo

# Never edit directly with regular editor
```

### Basic Configuration

**Allow user sudo:**

```bash
# In visudo
username ALL=(ALL) ALL

# Or group
%wheel ALL=(ALL) ALL
```

### Advanced Configuration

**Granular permissions:**

```bash
# Allow specific command
username ALL=(ALL) /usr/bin/pacman

# No password
username ALL=(ALL) NOPASSWD: ALL

# Specific host
username hostname=(ALL) ALL
```

---

## 🔧 Troubleshooting

### Permission Denied

**Check configuration:**

```bash
# Check sudo access
sudo -l

# Verify user in wheel group
groups

# Add to wheel group
sudo usermod -aG wheel username
```

### sudo Errors

**Check logs:**

```bash
# Check sudo logs
sudo journalctl -u sudo

# Or
cat /var/log/auth.log
```

---

## 📝 Summary

This guide covered sudo installation, configuration, and usage for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[User and Groups](Linux-User-Groups)** - User management
- **[Security Configuration](Linux-Security-Configuration)** - Security setup
- **[PAM Guide](Linux-PAM-Guide)** - Authentication
- **sudo Documentation**: `man sudo`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

