# 🔐 Linux PAM Guide

Complete beginner-friendly guide to PAM (Pluggable Authentication Modules) on Linux, covering Arch Linux, CachyOS, and other distributions including authentication configuration, security policies, and user authentication.

---

## 📋 Table of Contents

1. [Understanding PAM](#understanding-pam)
2. [PAM Configuration](#pam-configuration)
3. [PAM Modules](#pam-modules)
4. [Common Configurations](#common-configurations)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding PAM

### What is PAM?

**PAM** (Pluggable Authentication Modules) manages authentication.

**Functions:**
- **Authentication**: Verify user identity
- **Authorization**: Control access
- **Session management**: Manage user sessions
- **Password management**: Handle password policies

**Why it matters:**
- **Security**: Centralized authentication
- **Flexibility**: Modular authentication
- **Policy control**: Enforce security policies

---

## ⚙️ PAM Configuration

### Configuration Files

**PAM configs:**

```bash
# System PAM config
/etc/pam.d/

# Common configs
/etc/pam.d/login
/etc/pam.d/sudo
/etc/pam.d/passwd
```

### Edit Configuration

**Modify config:**

```bash
# Edit PAM config
sudo vim /etc/pam.d/login

# Be careful - can lock you out
```

---

## 🔧 PAM Modules

### Common Modules

**Available modules:**

- **pam_unix**: Traditional Unix authentication
- **pam_ldap**: LDAP authentication
- **pam_sss**: SSSD authentication
- **pam_faillock**: Account locking
- **pam_cracklib**: Password strength

### Module Types

**PAM types:**

- **auth**: Authentication
- **account**: Account management
- **session**: Session management
- **password**: Password management

---

## 💡 Common Configurations

### Password Policy

**Enforce strong passwords:**

```bash
# Edit password config
sudo vim /etc/pam.d/passwd
```

**Add:**

```
password required pam_cracklib.so retry=3 minlen=8
password required pam_unix.so sha512 shadow
```

### Account Locking

**Lock after failed attempts:**

```bash
# Edit login config
sudo vim /etc/pam.d/login
```

**Add:**

```
auth required pam_faillock.so preauth
auth required pam_faillock.so authfail
```

---

## 🔧 Troubleshooting

### Authentication Errors

**Check PAM:**

```bash
# Test PAM config
pam_test

# Check logs
journalctl -u pam
```

### Locked Out

**Recovery:**

```bash
# Boot from live USB
# Mount system
# Edit PAM config
# Or reset password
```

---

## 📝 Summary

This guide covered PAM configuration, authentication modules, and security policies for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Security Configuration](Linux-Security-Configuration)** - Security setup
- **[User and Groups](Linux-User-Groups)** - User management
- **PAM Documentation**: `man pam`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

