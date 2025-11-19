# 🌐 Arch Linux Web Servers Guide

Complete beginner-friendly guide to web servers on Arch Linux, including Apache, Nginx, and web server configuration.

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
# Install Apache
sudo pacman -S apache

# Enable service
sudo systemctl enable httpd
sudo systemctl start httpd

# Check status
systemctl status httpd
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
# Install Nginx
sudo pacman -S nginx

# Enable service
sudo systemctl enable nginx
sudo systemctl start nginx

# Check status
systemctl status nginx
```

### Nginx Configuration

**Configure Nginx:**

```bash
# Edit config
sudo vim /etc/nginx/nginx.conf

# Edit site config
sudo vim /etc/nginx/sites-available/example
```

### Test Nginx

**Test server:**

```bash
# Check if running
curl http://localhost

# Or open browser
# http://localhost
```

---

## ⚙️ Web Server Configuration

### Virtual Hosts

**Apache virtual host:**

```apache
<VirtualHost *:80>
    ServerName example.com
    DocumentRoot /var/www/example
</VirtualHost>
```

**Nginx server block:**

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/example;
}
```

### SSL/TLS

**Install certificates:**

```bash
# Install certbot
sudo pacman -S certbot certbot-apache certbot-nginx

# Get certificate
sudo certbot --apache
sudo certbot --nginx
```

---

## 🔧 Troubleshooting

### Server Not Starting

**Check logs:**

```bash
# Apache logs
sudo journalctl -u httpd

# Nginx logs
sudo journalctl -u nginx

# Check config
sudo apachectl configtest
sudo nginx -t
```

### Port Conflicts

**Check ports:**

```bash
# Check listening ports
ss -tlnp | grep :80
ss -tlnp | grep :443
```

---

## 📝 Summary

This guide covered Apache, Nginx, web server configuration, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Networking](Arch-Linux-Networking)** - Network setup
- **[Arch Linux Security Configuration](Arch-Linux-Security-Configuration)** - Security
- **ArchWiki Web Servers**: https://wiki.archlinux.org/title/List_of_applications/Internet#Web_servers

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

