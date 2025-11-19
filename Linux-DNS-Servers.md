# 🌐 Linux DNS Servers Guide

Complete beginner-friendly guide to DNS servers on Linux, covering Arch Linux, CachyOS, and other distributions including Bind, dnsmasq, and DNS server configuration.

---

## 📋 Table of Contents

1. [Bind Setup](#bind-setup)
2. [dnsmasq Setup](#dnsmasq-setup)
3. [DNS Configuration](#dns-configuration)
4. [Troubleshooting](#troubleshooting)

---

## 🔧 Bind Setup

### Install Bind

**Install Bind:**

```bash
# Arch/CachyOS
sudo pacman -S bind

# Enable service
sudo systemctl enable --now named.service
```

**Debian/Ubuntu:**

```bash
sudo apt install bind9
```

**Fedora:**

```bash
sudo dnf install bind
```

### Configure Bind

**Edit config:**

```bash
# Edit named config
sudo vim /etc/named.conf
```

---

## 🚀 dnsmasq Setup

### Install dnsmasq

**Install dnsmasq:**

```bash
# Arch/CachyOS
sudo pacman -S dnsmasq

# Enable service
sudo systemctl enable --now dnsmasq.service
```

**Debian/Ubuntu:**

```bash
sudo apt install dnsmasq
```

**Fedora:**

```bash
sudo dnf install dnsmasq
```

### Configure dnsmasq

**Edit config:**

```bash
# Edit config
sudo vim /etc/dnsmasq.conf
```

**Settings:**

```
domain-needed
bogus-priv
listen-address=127.0.0.1
```

---

## ⚙️ DNS Configuration

### Test DNS

**Test server:**

```bash
# Test DNS
dig @localhost example.com

# Or
nslookup example.com localhost
```

---

## 🔧 Troubleshooting

### DNS Not Working

**Check service:**

```bash
# Check status
systemctl status dnsmasq

# Check logs
journalctl -u dnsmasq
```

---

## 📝 Summary

This guide covered DNS servers for Arch Linux, CachyOS, and other distributions, including Bind and dnsmasq.

---

## 🔗 Next Steps

- **[Networking](Linux-Networking)** - Network setup
- **[Security Configuration](Linux-Security-Configuration)** - Security
- **ArchWiki DNS**: https://wiki.archlinux.org/title/Domain_name_resolution

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

