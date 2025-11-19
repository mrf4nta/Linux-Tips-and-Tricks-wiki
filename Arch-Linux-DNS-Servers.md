# 🌐 Arch Linux DNS Servers Guide

Complete beginner-friendly guide to DNS servers on Arch Linux, including Bind, dnsmasq, and DNS server configuration.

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
# Install Bind
sudo pacman -S bind

# Enable service
sudo systemctl enable named
sudo systemctl start named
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
# Install dnsmasq
sudo pacman -S dnsmasq

# Enable service
sudo systemctl enable dnsmasq
sudo systemctl start dnsmasq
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
# Query DNS
dig @localhost example.com

# Or
nslookup example.com localhost
```

---

## 🔧 Troubleshooting

### DNS Not Resolving

**Check logs:**

```bash
# Check dnsmasq logs
sudo journalctl -u dnsmasq

# Check Bind logs
sudo journalctl -u named
```

---

## 📝 Summary

This guide covered Bind, dnsmasq, DNS configuration, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Networking](Arch-Linux-Networking)** - Network setup
- **[Arch Linux Web Servers](Arch-Linux-Web-Servers)** - Web servers
- **ArchWiki DNS**: https://wiki.archlinux.org/title/DNS_server

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

