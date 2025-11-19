# 📧 Linux Email Clients Guide

Complete beginner-friendly guide to email clients on Linux, covering Arch Linux, CachyOS, and other distributions including Thunderbird, Evolution, Mutt, and email client configuration.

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
# Arch/CachyOS
sudo pacman -S thunderbird

# Launch
thunderbird
```

**Debian/Ubuntu:**

```bash
sudo apt install thunderbird
```

**Fedora:**

```bash
sudo dnf install thunderbird
```

### Evolution

**Install Evolution:**

```bash
# Arch/CachyOS
sudo pacman -S evolution

# Launch
evolution
```

### Geary

**Install Geary:**

```bash
# Arch/CachyOS
sudo pacman -S geary

# Launch
geary
```

---

## ⌨️ Terminal Email Clients

### Mutt

**Install Mutt:**

```bash
# Arch/CachyOS
sudo pacman -S mutt

# Launch
mutt
```

### Alpine

**Install Alpine:**

```bash
# Arch/CachyOS
sudo pacman -S alpine

# Launch
alpine
```

---

## ⚙️ Email Configuration

### IMAP Setup

**Configure IMAP:**

```
Server: imap.example.com
Port: 993
Security: SSL/TLS
```

### POP3 Setup

**Configure POP3:**

```
Server: pop3.example.com
Port: 995
Security: SSL/TLS
```

---

## 🔧 Troubleshooting

### Email Not Working

**Check configuration:**

```bash
# Check network
ping imap.example.com

# Check ports
telnet imap.example.com 993
```

---

## 📝 Summary

This guide covered email clients for Arch Linux, CachyOS, and other distributions, including GUI and terminal clients.

---

## 🔗 Next Steps

- **[Networking](Linux-Networking)** - Network setup
- **[Security Configuration](Linux-Security-Configuration)** - Security
- **ArchWiki Email Clients**: https://wiki.archlinux.org/title/List_of_applications/Internet#Email_clients

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

