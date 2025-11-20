# 👤 Linux useradd Guide

Complete beginner-friendly guide to useradd on Linux, covering Arch Linux, CachyOS, and other distributions including creating users, user configuration, and user management.

---

## 📋 Table of Contents

1. [Understanding useradd](#understanding-useradd)
2. [Creating Users](#creating-users)
3. [User Configuration](#user-configuration)
4. [User Management](#user-management)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding useradd

### What is useradd?

**useradd** creates new user accounts.

**Uses:**
- **Create users**: Add new user accounts
- **Set defaults**: Configure user defaults
- **User management**: Manage system users
- **Multi-user systems**: Support multiple users

**Why it matters:**
- **Security**: Separate user accounts
- **Organization**: Organize system access
- **Permissions**: Control file access

---

## 👥 Creating Users

### Basic User Creation

**Create user:**

```bash
# Create user
sudo useradd username

# Create with home directory
sudo useradd -m username

# Set password
sudo passwd username
```

### User with Groups

**Add to groups:**

```bash
# Create user in wheel group
sudo useradd -m -G wheel username

# Create with specific UID
sudo useradd -m -u 1001 username
```

---

## ⚙️ User Configuration

### User Options

**Common options:**

```bash
# Create user with options
sudo useradd -m -s /bin/bash -G wheel,users username

# Options:
# -m: Create home directory
# -s: Set shell
# -G: Add to groups
# -u: Set UID
# -g: Set primary group
```

### Default Shell

**Set shell:**

```bash
# Create with zsh
sudo useradd -m -s /bin/zsh username

# Create with fish
sudo useradd -m -s /usr/bin/fish username
```

---

## 🔧 User Management

### Modify User

**Change user:**

```bash
# Modify user
sudo usermod -aG group username

# Change shell
sudo usermod -s /bin/zsh username

# Lock account
sudo usermod -L username
```

### Delete User

**Remove user:**

```bash
# Delete user
sudo userdel username

# Delete with home directory
sudo userdel -r username
```

---

## 🔧 Troubleshooting

### User Creation Errors

**Check issues:**

```bash
# Check if user exists
id username

# Check groups
groups username

# Check home directory
ls -la /home/username
```

---

## 📝 Summary

This guide covered useradd usage, user creation, and management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[User and Groups](Linux-User-Groups)** - User management
- **[passwd Guide](Linux-passwd-Guide)** - Password management
- **[sudo Guide](Linux-sudo-Guide)** - sudo setup
- **useradd Documentation**: `man useradd`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

