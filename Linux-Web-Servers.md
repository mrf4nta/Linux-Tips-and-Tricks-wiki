# 🌐 Linux Web Servers Guide

Complete beginner-friendly guide to web servers on Linux, covering Arch Linux, CachyOS, and other distributions including Apache, Nginx, and web server configuration.

---

## 📋 Table of Contents

1. [Apache](#apache)
2. [Nginx](#nginx)
3. [Web Server Configuration](#web-server-configuration)
4. [Troubleshooting](#troubleshooting)

---

## 🦅 Apache

### Install Apache

**Install Apache:**

```bash
# Arch/CachyOS
sudo pacman -S apache

# Enable service
sudo systemctl enable --now httpd.service

# Check status
systemctl status httpd
```

**Debian/Ubuntu:**

```bash
sudo apt install apache2
```

**Fedora:**

```bash
sudo dnf install httpd
```

### Apache Configuration

**Configure Apache:**

```bash
# Edit config
sudo vim /etc/httpd/conf/httpd.conf

# Edit virtual hosts
sudo vim /etc/httpd/conf/extra/httpd-vhosts.conf
```

### Test Apache

**Test server:**

```bash
# Check if running
curl http://localhost

# Or open browser
# http://localhost
```

---

## 🚀 Nginx

### Install Nginx

**Install Nginx:**

```bash
# Arch/CachyOS
sudo pacman -S nginx

# Enable service
sudo systemctl enable --now nginx.service

# Check status
systemctl status nginx
```

**Debian/Ubuntu:**

```bash
sudo apt install nginx
```

**Fedora:**

```bash
sudo dnf install nginx
```

### Nginx Configuration

**Configure Nginx:**

```bash
# Edit config
sudo vim /etc/nginx/nginx.conf

# Edit sites
sudo vim /etc/nginx/sites-available/default
```

---

## ⚙️ Web Server Configuration

### Virtual Hosts

**Apache:**

```bash
# Create virtual host
sudo vim /etc/httpd/conf/extra/httpd-vhosts.conf
```

**Nginx:**

```bash
# Create server block
sudo vim /etc/nginx/sites-available/example.com
```

---

## 🔧 Troubleshooting

### Server Not Starting

**Check logs:**

```bash
# Apache logs
journalctl -u httpd

# Nginx logs
journalctl -u nginx
```

---

## 📝 Summary

This guide covered web servers for Arch Linux, CachyOS, and other distributions, including Apache and Nginx.

---

## 🔗 Next Steps

- **[Networking](Linux-Networking)** - Network setup
- **[Security Configuration](Linux-Security-Configuration)** - Security
- **ArchWiki Apache**: https://wiki.archlinux.org/title/Apache_HTTP_Server
- **ArchWiki Nginx**: https://wiki.archlinux.org/title/Nginx

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

