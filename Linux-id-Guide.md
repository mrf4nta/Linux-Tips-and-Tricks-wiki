# 🆔 Linux id Guide

Complete beginner-friendly guide to id on Linux, covering Arch Linux, CachyOS, and other distributions including user identification, group information, and user context.

---

## 📋 Table of Contents

1. [Understanding id](#understanding-id)
2. [id Basics](#id-basics)
3. [User Information](#user-information)
4. [Group Information](#group-information)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding id

### What is id?

**id** displays user and group IDs.

**Uses:**
- **User ID**: Show UID
- **Group ID**: Show GID
- **Groups**: List all groups
- **User context**: Check user information

**Why it matters:**
- **Permissions**: Understand user context
- **Troubleshooting**: Debug permission issues
- **Scripts**: User-aware automation

---

## 🆔 id Basics

### Current User

**Show your info:**

```bash
# Show current user info
id

# Output: uid=1000(username) gid=1000(group) groups=1000(group),...
```

### Specific User

**Check user:**

```bash
# Show user info
id username

# Show root
id root
```

---

## 👤 User Information

### User ID Only

**Show UID:**

```bash
# Show UID
id -u

# Show UID of user
id -u username
```

### Username Only

**Show username:**

```bash
# Show username
id -un

# Or
id -u -n
```

---

## 👥 Group Information

### Group ID Only

**Show GID:**

```bash
# Show GID
id -g

# Show GID of user
id -g username
```

### All Groups

**List groups:**

```bash
# Show all groups
id -Gn

# Show group IDs
id -G
```

---

## 🔧 Troubleshooting

### id Not Found

**Check installation:**

```bash
# Check id
which id

# Usually in coreutils
# Install if missing
sudo pacman -S coreutils
```

---

## 📝 Summary

This guide covered id usage, user/group information, and user context for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[whoami Guide](Linux-whoami-Guide)** - Current user
- **[User and Groups](Linux-User-Groups)** - User management
- **id Documentation**: `man id`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

