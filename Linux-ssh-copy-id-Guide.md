# 📋 Linux ssh-copy-id Guide

Complete beginner-friendly guide to ssh-copy-id on Linux, covering Arch Linux, CachyOS, and other distributions including copying SSH keys to servers, key-based authentication setup, and passwordless login.

---

## 📋 Table of Contents

1. [ssh-copy-id Basics](#ssh-copy-id-basics)
2. [Copying Keys](#copying-keys)
3. [Key-Based Authentication](#key-based-authentication)
4. [Troubleshooting](#troubleshooting)

---

## 📋 ssh-copy-id Basics

### Copy Key to Server

**Basic usage:**

```bash
# Copy public key to server
ssh-copy-id user@server

# Copies ~/.ssh/id_rsa.pub to server
```

### Specific Key

**Use specific key:**

```bash
# Use specific key
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server

# -i = identity (specific key file)
```

---

## 📤 Copying Keys

### Default Key

**Default public key:**

```bash
# Copy default key
ssh-copy-id user@server

# Uses ~/.ssh/id_rsa.pub by default
```

### Custom Port

**Non-standard port:**

```bash
# Custom SSH port
ssh-copy-id -p 2222 user@server

# -p = port (custom SSH port)
```

---

## 🔐 Key-Based Authentication

### After Copying

**Test connection:**

```bash
# After copying key, test connection
ssh user@server

# Should connect without password
```

### Multiple Keys

**Copy multiple keys:**

```bash
# Copy different key
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@server

# Adds key to authorized_keys
```

---

## 🔧 Troubleshooting

### ssh-copy-id Not Found

**Check installation:**

```bash
# Check ssh-copy-id
which ssh-copy-id

# Install if missing
sudo pacman -S openssh
```

### Permission Denied

**Fix permissions:**

```bash
# On server, fix permissions
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

---

## 📝 Summary

This guide covered ssh-copy-id usage, key copying, and passwordless authentication setup for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[ssh-keygen Guide](Linux-ssh-keygen-Guide)** - Generate keys
- **[SSH Configuration](Linux-SSH-Configuration)** - SSH setup
- **[ssh-agent Guide](Linux-ssh-agent-Guide)** - Key agent
- **ssh-copy-id Documentation**: `man ssh-copy-id`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

