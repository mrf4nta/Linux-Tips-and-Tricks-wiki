# 🔍 Linux getent Guide

Complete beginner-friendly guide to getent on Linux, covering Arch Linux, CachyOS, and other distributions including database lookups, user information, and system database queries.

---

## 📋 Table of Contents

1. [getent Basics](#getent-basics)
2. [User Database](#user-database)
3. [Group Database](#group-database)
4. [Host Database](#host-database)
5. [Troubleshooting](#troubleshooting)

---

## 🔍 getent Basics

### Query Database

**Basic usage:**

```bash
# Query passwd database
getent passwd username

# Shows user information
```

### All Entries

**All users:**

```bash
# All users
getent passwd

# Shows all user entries
```

---

## 👥 User Database

### User Information

**User lookup:**

```bash
# User information
getent passwd username

# Shows:
# - Username
# - Password (x)
# - UID
# - GID
# - GECOS
# - Home directory
# - Shell
```

### User ID

**By UID:**

```bash
# By UID
getent passwd 1000

# Finds user by UID
```

---

## 👨‍👩‍👧‍👦 Group Database

### Group Information

**Group lookup:**

```bash
# Group information
getent group groupname

# Shows group details
```

### Group Members

**Group members:**

```bash
# Group members
getent group users

# Shows group members
```

---

## 🌐 Host Database

### Host Lookup

**Host information:**

```bash
# Host lookup
getent hosts hostname

# Shows host IP address
```

### Services

**Service lookup:**

```bash
# Service lookup
getent services http

# Shows service information
```

---

## 🔧 Troubleshooting

### getent Not Found

**Check installation:**

```bash
# getent is part of glibc
# Usually pre-installed

# Check getent
which getent
```

---

## 📝 Summary

This guide covered getent usage, database lookups, and system database queries for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[id Guide](Linux-id-Guide)** - User and group IDs
- **[User and Groups](Linux-User-Groups)** - User management
- **[Networking](Linux-Networking)** - Network configuration
- **getent Documentation**: `man getent`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

