# 🔐 Linux gpg Guide

Complete beginner-friendly guide to gpg on Linux, covering Arch Linux, CachyOS, and other distributions including encryption, digital signatures, key management, and secure communication.

---

## 📋 Table of Contents

1. [gpg Installation](#gpg-installation)
2. [gpg Basics](#gpg-basics)
3. [Key Management](#key-management)
4. [Encryption and Signing](#encryption-and-signing)
5. [Troubleshooting](#troubleshooting)

---

## 📦 gpg Installation

### Install gpg

**Arch/CachyOS:**

```bash
# Install GnuPG
sudo pacman -S gnupg
```

**Debian/Ubuntu:**

```bash
sudo apt install gnupg
```

**Fedora:**

```bash
sudo dnf install gnupg
```

---

## 🔐 gpg Basics

### Generate Key

**Create keypair:**

```bash
# Generate key
gpg --full-generate-key

# Follow prompts
```

### List Keys

**Show keys:**

```bash
# List keys
gpg --list-keys

# Shows public keys
gpg --list-secret-keys

# Shows private keys
```

---

## 🔑 Key Management

### Export Key

**Export public key:**

```bash
# Export public key
gpg --export -a "Your Name" > public.key

# -a = ASCII armor
```

### Import Key

**Import key:**

```bash
# Import public key
gpg --import public.key

# Imports key
```

---

## 🔒 Encryption and Signing

### Encrypt File

**Encrypt file:**

```bash
# Encrypt file
gpg -e -r "Recipient" file.txt

# -e = encrypt
# -r = recipient
```

### Sign File

**Sign file:**

```bash
# Sign file
gpg --sign file.txt

# Creates file.txt.gpg
```

---

## 🔧 Troubleshooting

### gpg Not Found

**Check installation:**

```bash
# Check gpg
which gpg

# Install if missing
sudo pacman -S gnupg
```

---

## 📝 Summary

This guide covered gpg usage, encryption, signing, and key management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Package Signing](Linux-Package-Signing)** - Package verification
- **[Security Configuration](Linux-Security-Configuration)** - Security setup
- **gpg Documentation**: `man gpg`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

