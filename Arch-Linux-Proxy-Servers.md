# 🔄 Arch Linux Proxy Servers Guide

Complete beginner-friendly guide to proxy servers on Arch Linux, including Squid, and proxy server configuration.

---

## 📋 Table of Contents

1. [Squid Setup](#squid-setup)
2. [Proxy Configuration](#proxy-configuration)
3. [Troubleshooting](#troubleshooting)

---

## 🦑 Squid Setup

### Install Squid

**Install Squid:**

```bash
# Install Squid
sudo pacman -S squid

# Enable service
sudo systemctl enable squid
sudo systemctl start squid
```

### Configure Squid

**Edit config:**

```bash
# Edit config
sudo vim /etc/squid/squid.conf
```

**Settings:**

```
http_port 3128
acl localnet src 192.168.0.0/16
http_access allow localnet
```

---

## ⚙️ Proxy Configuration

### Test Proxy

**Test:**

```bash
# Test proxy
curl -x http://localhost:3128 http://example.com
```

---

## 🔧 Troubleshooting

### Proxy Not Working

**Check logs:**

```bash
# Check Squid logs
sudo journalctl -u squid

# Check access logs
sudo tail -f /var/log/squid/access.log
```

---

## 📝 Summary

This guide covered Squid, proxy configuration, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Networking](Arch-Linux-Networking)** - Network setup
- **[Arch Linux Web Servers](Arch-Linux-Web-Servers)** - Web servers
- **ArchWiki Proxy**: https://wiki.archlinux.org/title/Proxy_server

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

