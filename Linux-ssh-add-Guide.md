# ➕ Linux ssh-add Guide

Complete beginner-friendly guide to ssh-add on Linux, covering Arch Linux, CachyOS, and other distributions including adding SSH keys to agent, key management, and passwordless authentication.

---

## 📋 Table of Contents

1. [Understanding ssh-add](#understanding-ssh-add)
2. [ssh-add Basics](#ssh-add-basics)
3. [Adding Keys](#adding-keys)
4. [Key Management](#key-management)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding ssh-add

### What is ssh-add?

**ssh-add** adds SSH keys to ssh-agent.

**Uses:**
- **Add keys**: Add keys to agent
- **Key management**: Manage loaded keys
- **Passwordless auth**: Enable passwordless authentication
- **Key caching**: Cache decrypted keys

**Why it matters:**
- **Convenience**: Avoid repeated passphrase entry
- **Key management**: Manage SSH keys
- **Automation**: Enable automated SSH

---

## ➕ ssh-add Basics

### Add Default Keys

**Basic usage:**

```bash
# Add default keys
ssh-add

# Adds default keys (~/.ssh/id_*)
```

### List Keys

**Show loaded keys:**

```bash
# List loaded keys
ssh-add -l

# Shows fingerprint of loaded keys
```

---

## 🔑 Adding Keys

### Add Specific Key

**Add key:**

```bash
# Add specific key
ssh-add ~/.ssh/id_ed25519

# Adds key (prompts for passphrase)
```

### Add All Keys

**Add all:**

```bash
# Add all keys in ~/.ssh
ssh-add ~/.ssh/*

# Adds all keys
```

---

## 🔧 Key Management

### Delete Key

**Remove key:**

```bash
# Remove key
ssh-add -d ~/.ssh/id_ed25519

# -d = delete (removes key)
```

### Clear All Keys

**Remove all:**

```bash
# Clear all keys
ssh-add -D

# -D = delete all (removes all keys)
```

---

## 🔧 Troubleshooting

### Agent Not Running

**Start agent:**

```bash
# Start agent first
eval "$(ssh-agent -s)"

# Then add keys
ssh-add ~/.ssh/id_ed25519
```

---

## 📝 Summary

This guide covered ssh-add usage, key management, and passwordless authentication for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[ssh-keygen Guide](Linux-ssh-keygen-Guide)** - Generate keys
- **[ssh-agent Guide](Linux-ssh-agent-Guide)** - Key agent
- **[SSH Configuration](Linux-SSH-Configuration)** - SSH setup
- **ssh-add Documentation**: `man ssh-add`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

