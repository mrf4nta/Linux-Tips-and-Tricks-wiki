# 📧 Linux Mail Servers Guide

Complete beginner-friendly guide to mail servers on Linux, covering Arch Linux, CachyOS, and other distributions including Postfix, Dovecot, and mail server configuration.

---

## 📋 Table of Contents

1. [Postfix Setup](#postfix-setup)
2. [Dovecot Setup](#dovecot-setup)
3. [Mail Server Configuration](#mail-server-configuration)
4. [Troubleshooting](#troubleshooting)

---

## 📮 Postfix Setup

### Install Postfix

**Install Postfix:**

```bash
# Arch/CachyOS
sudo pacman -S postfix

# Enable service
sudo systemctl enable --now postfix.service
```

**Debian/Ubuntu:**

```bash
sudo apt install postfix
```

**Fedora:**

```bash
sudo dnf install postfix
```

### Configure Postfix

**Edit config:**

```bash
# Edit main config
sudo vim /etc/postfix/main.cf
```

**Settings:**

```
myhostname = mail.example.com
mydomain = example.com
myorigin = $mydomain
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, $mydomain
```

---

## 📥 Dovecot Setup

### Install Dovecot

**Install Dovecot:**

```bash
# Arch/CachyOS
sudo pacman -S dovecot

# Enable service
sudo systemctl enable --now dovecot.service
```

**Debian/Ubuntu:**

```bash
sudo apt install dovecot-core dovecot-imapd
```

**Fedora:**

```bash
sudo dnf install dovecot
```

### Configure Dovecot

**Edit config:**

```bash
# Edit config
sudo vim /etc/dovecot/dovecot.conf
```

---

## ⚙️ Mail Server Configuration

### Test Mail Server

**Test sending:**

```bash
# Send test email
echo "Test" | mail -s "Test Subject" user@example.com
```

---

## 🔧 Troubleshooting

### Mail Not Sending

**Check logs:**

```bash
# Postfix logs
journalctl -u postfix

# Dovecot logs
journalctl -u dovecot
```

---

## 📝 Summary

This guide covered mail servers for Arch Linux, CachyOS, and other distributions, including Postfix and Dovecot.

---

## 🔗 Next Steps

- **[Networking](Linux-Networking)** - Network setup
- **[Security Configuration](Linux-Security-Configuration)** - Security
- **ArchWiki Postfix**: https://wiki.archlinux.org/title/Postfix

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

