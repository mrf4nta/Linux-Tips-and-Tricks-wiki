# 🔐 Arch Linux Package Signing Guide

Complete beginner-friendly guide to package signing on Arch Linux, including GPG keys, package verification, and signing configuration.

---

## 📋 Table of Contents

1. [Understanding Package Signing](#understanding-package-signing)
2. [GPG Key Setup](#gpg-key-setup)
3. [Package Verification](#package-verification)
4. [Signing Packages](#signing-packages)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Package Signing

### What is Package Signing?

**Package signing** verifies package authenticity.

**Benefits:**
- Verify package integrity
- Prevent tampering
- Ensure authenticity

---

## 🔑 GPG Key Setup

### Initialize GPG

**Setup GPG:**

```bash
# Install GPG
sudo pacman -S gnupg

# Generate key
gpg --full-generate-key

# List keys
gpg --list-keys
```

### Import Arch Keys

**Import keys:**

```bash
# Import Arch master keys
sudo pacman-key --init
sudo pacman-key --populate archlinux
```

---

## ✅ Package Verification

### Verify Packages

**Check signatures:**

```bash
# Verify package
pacman -Qkk package-name

# Verify database
sudo pacman-key --verify
```

### Check Keyring

**Manage keyring:**

```bash
# List keys
pacman-key --list-keys

# Refresh keys
sudo pacman-key --refresh-keys
```

---

## ✍️ Signing Packages

### Sign Package

**Sign with makepkg:**

```bash
# Edit makepkg.conf
vim ~/.makepkg.conf
```

**Add:**

```
GPGKEY="your-key-id"
```

**Build signed:**

```bash
makepkg --sign
```

---

## 🔧 Troubleshooting

### Key Errors

**Fix keys:**

```bash
# Refresh keys
sudo pacman-key --refresh-keys

# Update keyring (use -Syu to avoid dependency issues)
sudo pacman -Syu archlinux-keyring
```

---

## 📝 Summary

This guide covered package signing, GPG keys, verification, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Package Management](Arch-Linux-Package-Management)** - Package management
- **[Arch Linux Security Configuration](Arch-Linux-Security-Configuration)** - Security
- **ArchWiki Package Signing**: https://wiki.archlinux.org/title/Pacman/Package_signing

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

