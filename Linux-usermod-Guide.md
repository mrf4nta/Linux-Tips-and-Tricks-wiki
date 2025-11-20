# 👤 Linux usermod Guide

Complete beginner-friendly guide to usermod on Linux, covering Arch Linux, CachyOS, and other distributions including modifying users, changing user properties, and user account management.

---

## 📋 Table of Contents

1. [Understanding usermod](#understanding-usermod)
2. [Modifying Users](#modifying-users)
3. [User Properties](#user-properties)
4. [Group Management](#group-management)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding usermod

### What is usermod?

**usermod** modifies existing user accounts.

**Uses:**
- **Change properties**: Modify user settings
- **Add groups**: Add user to groups
- **Change shell**: Update default shell
- **Lock/unlock**: Disable/enable accounts

**Why it matters:**
- **User management**: Update user accounts
- **Permissions**: Modify user access
- **Configuration**: Change user settings

---

## 🔧 Modifying Users

### Change Shell

**Update shell:**

```bash
# Change user shell
sudo usermod -s /bin/zsh username

# Change to fish
sudo usermod -s /usr/bin/fish username
```

### Change Home Directory

**Move home:**

```bash
# Change home directory
sudo usermod -d /new/home/username -m username

# -m moves files
```

---

## ⚙️ User Properties

### Change UID

**Update user ID:**

```bash
# Change UID
sudo usermod -u 1001 username

# Update file ownership
sudo find /home/username -user old-uid -exec chown username {} \;
```

### Change GID

**Update group:**

```bash
# Change primary group
sudo usermod -g groupname username

# Or by GID
sudo usermod -g 1001 username
```

---

## 👥 Group Management

### Add to Groups

**Add groups:**

```bash
# Add to group (append)
sudo usermod -aG groupname username

# Add to multiple groups
sudo usermod -aG group1,group2 username
```

### Set Groups

**Replace groups:**

```bash
# Set groups (replaces)
sudo usermod -G group1,group2 username

# Note: -G replaces, -aG appends
```

---

## 🔧 Troubleshooting

### usermod Errors

**Check user:**

```bash
# Verify user exists
id username

# Check current groups
groups username

# Check home directory
ls -la /home/username
```

---

## 📝 Summary

This guide covered usermod usage, user modification, and account management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[useradd Guide](Linux-useradd-Guide)** - User creation
- **[User and Groups](Linux-User-Groups)** - User management
- **[groupadd Guide](Linux-groupadd-Guide)** - Group management
- **usermod Documentation**: `man usermod`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

