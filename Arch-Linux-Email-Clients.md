# 📧 Arch Linux Email Clients Guide

Complete beginner-friendly guide to email clients on Arch Linux, including Thunderbird, Evolution, Mutt, and email client configuration.

---

## 📋 Table of Contents

1. [GUI Email Clients](#gui-email-clients)
2. [Terminal Email Clients](#terminal-email-clients)
3. [Email Configuration](#email-configuration)
4. [Troubleshooting](#troubleshooting)

---

## 🖥️ GUI Email Clients

### Thunderbird

**Install Thunderbird:**

```bash
# Install Thunderbird
sudo pacman -S thunderbird

# Launch
thunderbird
```

### Evolution

**Install Evolution:**

```bash
# Install Evolution
sudo pacman -S evolution

# Launch
evolution
```

### Geary

**Install Geary:**

```bash
# Install Geary
sudo pacman -S geary

# Launch
geary
```

---

## ⌨️ Terminal Email Clients

### Mutt

**Install Mutt:**

```bash
# Install Mutt
sudo pacman -S mutt

# Launch
mutt
```

### Alpine

**Install Alpine:**

```bash
# Install Alpine
sudo pacman -S alpine

# Launch
alpine
```

---

## ⚙️ Email Configuration

### Thunderbird Setup

**Configure account:**

1. **Launch Thunderbird**
2. **File > New > Existing Mail Account**
3. **Enter email and password**
4. **Configure server settings**

### Mutt Configuration

**Configure Mutt:**

```bash
# Create config
vim ~/.muttrc
```

**Example:**

```
set imap_user = "user@example.com"
set imap_pass = "password"
set smtp_url = "smtp://user@example.com@smtp.example.com:587/"
set smtp_pass = "password"
```

---

## 🔧 Troubleshooting

### Connection Issues

**Check settings:**

```bash
# Test IMAP
telnet imap.example.com 993

# Test SMTP
telnet smtp.example.com 587
```

### Authentication Errors

**Check credentials:**

```bash
# Verify username/password
# Check app passwords if using 2FA
```

---

## 📝 Summary

This guide covered GUI and terminal email clients, configuration, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Networking](Arch-Linux-Networking)** - Network setup
- **[Arch Linux Security Configuration](Arch-Linux-Security-Configuration)** - Security
- **ArchWiki Email Clients**: https://wiki.archlinux.org/title/List_of_applications/Internet#Email_clients

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

