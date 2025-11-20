# 👤 Linux runuser Guide

Complete beginner-friendly guide to runuser on Linux, covering Arch Linux, CachyOS, and other distributions including running commands as different users, user switching, and privilege management.

---

## 📋 Table of Contents

1. [runuser Basics](#runuser-basics)
2. [Running as User](#running-as-user)
3. [User Switching](#user-switching)
4. [Environment](#environment)
5. [Troubleshooting](#troubleshooting)

---

## 👤 runuser Basics

### Run as User

**Basic usage:**

```bash
# Run command as user
runuser -l username -c 'command'

# -l = login shell
# -c = command
```

### Simple Usage

**Basic command:**

```bash
# Run as user
runuser -u username command

# -u = user (runs command as user)
```

---

## 🚀 Running as User

### Execute Command

**Run command:**

```bash
# Execute command
runuser -u username -c 'ls -la'

# Runs ls as specified user
```

### Login Shell

**With login shell:**

```bash
# Login shell
runuser -l username -c 'echo $HOME'

# -l = login (full login environment)
```

---

## 🔄 User Switching

### Switch User

**Change user:**

```bash
# Switch to user
runuser -l username

# Opens shell as user
```

### Without Login

**No login shell:**

```bash
# Without login
runuser -u username

# Runs shell without full login
```

---

## 🌍 Environment

### Preserve Environment

**Keep environment:**

```bash
# Preserve environment
runuser -u username -c 'env'

# Shows user's environment
```

### Custom Environment

**Set environment:**

```bash
# Custom environment
runuser -u username -c 'HOME=/custom command'

# Sets custom HOME
```

---

## 🔧 Troubleshooting

### runuser Not Found

**Check installation:**

```bash
# runuser is part of util-linux
# Usually pre-installed

# Check runuser
which runuser
```

---

## 📝 Summary

This guide covered runuser usage, user switching, and privilege management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[su Guide](Linux-su-Guide)** - Switch user
- **[sudo Guide](Linux-sudo-Guide)** - Execute as another user
- **[User and Groups](Linux-User-Groups)** - User management
- **runuser Documentation**: `man runuser`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

