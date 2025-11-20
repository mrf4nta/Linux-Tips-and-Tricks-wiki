# 🦅 Linux Apache Guide

Complete beginner-friendly guide to Apache HTTP Server on Linux, covering Arch Linux, CachyOS, and other distributions including installation, configuration, and virtual hosts.

---

## 📋 Table of Contents

1. [Apache Installation](#apache-installation)
2. [Apache Configuration](#apache-configuration)
3. [Virtual Hosts](#virtual-hosts)
4. [Modules](#modules)
5. [Troubleshooting](#troubleshooting)

---

## 📦 Apache Installation

### Install Apache

**Arch/CachyOS:**

```bash
# Install Apache
sudo pacman -S apache

# Enable service
sudo systemctl enable --now httpd

# Check status
systemctl status httpd
```

**Debian/Ubuntu:**

```bash
sudo apt install apache2
sudo systemctl enable apache2
```

**Fedora:**

```bash
sudo dnf install httpd
sudo systemctl enable httpd
```

### Verify Installation

**Test Apache:**

```bash
# Check if running
curl http://localhost

# Or open browser
# http://localhost
```

---

## ⚙️ Apache Configuration

### Main Configuration

**Edit config:**

```bash
# Edit main config
sudo vim /etc/httpd/conf/httpd.conf

# Or Debian/Ubuntu
sudo vim /etc/apache2/apache2.conf
```

### Basic Settings

**Common settings:**

```
ServerName localhost
DocumentRoot /srv/http
Listen 80
```

---

## 🌐 Virtual Hosts

### Create Virtual Host

**Apache (Arch):**

```bash
# Edit virtual hosts
sudo vim /etc/httpd/conf/extra/httpd-vhosts.conf
```

**Add:**

```
<VirtualHost *:80>
    ServerName example.com
    DocumentRoot /srv/http/example
</VirtualHost>
```

**Debian/Ubuntu:**

```bash
# Create site
sudo vim /etc/apache2/sites-available/example.com.conf

# Enable site
sudo a2ensite example.com
sudo systemctl reload apache2
```

---

## 🔌 Modules

### Enable Modules

**Arch/CachyOS:**

```bash
# Edit config
sudo vim /etc/httpd/conf/httpd.conf

# Uncomment modules
LoadModule rewrite_module modules/mod_rewrite.so
```

**Debian/Ubuntu:**

```bash
# Enable module
sudo a2enmod rewrite
sudo systemctl reload apache2
```

---

## 🔧 Troubleshooting

### Apache Not Starting

**Check logs:**

```bash
# Check service
systemctl status httpd

# Check logs
journalctl -u httpd

# Or error log
sudo tail -f /var/log/httpd/error_log
```

### Test Configuration

**Validate config:**

```bash
# Test configuration
sudo apachectl configtest

# Or
sudo httpd -t
```

---

## 📝 Summary

This guide covered Apache installation, configuration, and virtual hosts for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Web Servers](Linux-Web-Servers)** - Web server setup
- **[Networking](Linux-Networking)** - Network setup
- **Apache**: https://httpd.apache.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

