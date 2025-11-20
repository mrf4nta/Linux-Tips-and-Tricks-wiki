# 👤 Linux loginctl Guide

Complete beginner-friendly guide to loginctl on Linux, covering Arch Linux, CachyOS, and other distributions including user session management, login control, and session information.

---

## 📋 Table of Contents

1. [Understanding loginctl](#understanding-loginctl)
2. [loginctl Basics](#loginctl-basics)
3. [Session Management](#session-management)
4. [User Sessions](#user-sessions)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding loginctl

### What is loginctl?

**loginctl** controls user sessions (systemd).

**Uses:**
- **List sessions**: Show user sessions
- **Session management**: Manage sessions
- **User information**: Get user session info
- **Login control**: Control user logins

**Why it matters:**
- **Session management**: Manage user sessions
- **User information**: Get session details
- **System administration**: Administer user sessions

---

## 👤 loginctl Basics

### List Sessions

**Basic usage:**

```bash
# List all sessions
loginctl list-sessions

# Shows active sessions
```

### List Users

**Active users:**

```bash
# List logged in users
loginctl list-users

# Shows users with sessions
```

---

## 🔄 Session Management

### Session Information

**Get details:**

```bash
# Session information
loginctl show-session SESSION_ID

# Shows session details
```

### User Sessions

**User's sessions:**

```bash
# User sessions
loginctl list-sessions --user username

# Shows sessions for user
```

---

## 👥 User Sessions

### User Information

**User details:**

```bash
# User information
loginctl show-user username

# Shows user session details
```

### Lock Session

**Lock user:**

```bash
# Lock user session
sudo loginctl lock-session SESSION_ID

# Locks session
```

---

## 🔧 Troubleshooting

### loginctl Not Found

**Check systemd:**

```bash
# loginctl is part of systemd
# Usually pre-installed on systemd systems

# Check systemd
systemctl --version
```

---

## 📝 Summary

This guide covered loginctl usage, session management, and user session control for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[who Guide](Linux-who-Guide)** - Logged in users
- **[w Guide](Linux-w-Guide)** - User activity
- **[User and Groups](Linux-User-Groups)** - User management
- **loginctl Documentation**: `man loginctl`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

