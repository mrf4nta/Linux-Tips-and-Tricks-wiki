# 👥 Linux User and Groups Guide

Complete beginner-friendly guide to user and group management on Linux, covering Arch Linux, CachyOS, and other distributions including creating users, managing groups, permissions, and user administration.

---

## 📋 Table of Contents

1. [User Management](#user-management)
2. [Group Management](#group-management)
3. [Permissions](#permissions)
4. [User Administration](#user-administration)
5. [Troubleshooting](#troubleshooting)

---

## 👤 User Management

### Create User

**Add user:**

```bash
# Create user
sudo useradd -m -G wheel username

# Set password
sudo passwd username
```

### Modify User

**Modify user:**

```bash
# Change shell
sudo usermod -s /bin/zsh username

# Add to group
sudo usermod -aG group-name username

# Lock account
sudo usermod -L username

# Unlock account
sudo usermod -U username
```

### Delete User

**Remove user:**

```bash
# Remove user
sudo userdel username

# Remove with home
sudo userdel -r username
```

---

## 👥 Group Management

### Create Group

**Add group:**

```bash
# Create group
sudo groupadd group-name

# Add user to group
sudo usermod -aG group-name username
```

### Common Groups

**Important groups:**

- **wheel**: Sudo access
- **audio**: Audio device access
- **video**: Video device access
- **lp**: Printer access
- **scanner**: Scanner access

### Modify Group

**Modify group:**

```bash
# Add user to group
sudo usermod -aG group-name username

# Remove user from group
sudo gpasswd -d username group-name
```

---

## 🔐 Permissions

### File Permissions

**Set permissions:**

```bash
# Set permissions
chmod 755 file

# Set ownership
sudo chown user:group file
```

### Directory Permissions

**Set directory permissions:**

```bash
# Set permissions
chmod 755 directory

# Recursive
chmod -R 755 directory
```

---

## 👨‍💼 User Administration

### List Users

**List users:**

```bash
# List users
cat /etc/passwd

# List logged in
who

# List with details
w
```

### User Information

**Check user:**

```bash
# User info
id username

# Groups
groups username
```

---

## 🔧 Troubleshooting

### Permission Denied

**Fix permissions:**

```bash
# Check permissions
ls -l file

# Fix ownership
sudo chown user:group file
```

### User Not in Group

**Add to group:**

```bash
# Add to group
sudo usermod -aG group-name username

# Log out and back in
```

---

## 📝 Summary

This guide covered user and group management for Arch Linux, CachyOS, and other distributions, including creating users, managing groups, and permissions.

---

## 🔗 Next Steps

- **[Security Configuration](Linux-Security-Configuration)** - Security setup
- **[System Configuration](Linux-System-Configuration)** - System setup
- **ArchWiki Users and Groups**: https://wiki.archlinux.org/title/Users_and_groups

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

