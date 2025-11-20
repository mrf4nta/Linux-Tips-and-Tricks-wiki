# 📥 Linux wget and curl Guide

Complete beginner-friendly guide to wget and curl on Linux, covering Arch Linux, CachyOS, and other distributions including file downloads, HTTP requests, and web interactions.

---

## 📋 Table of Contents

1. [wget Installation](#wget-installation)
2. [wget Usage](#wget-usage)
3. [curl Installation](#curl-installation)
4. [curl Usage](#curl-usage)
5. [Troubleshooting](#troubleshooting)

---

## 📦 wget Installation

### Install wget

**Arch/CachyOS:**

```bash
# Install wget
sudo pacman -S wget

# Usually pre-installed
```

**Debian/Ubuntu:**

```bash
sudo apt install wget
```

**Fedora:**

```bash
sudo dnf install wget
```

---

## 📥 wget Usage

### Download File

**Basic download:**

```bash
# Download file
wget https://example.com/file.zip

# Download with output name
wget -O myfile.zip https://example.com/file.zip

# Resume download
wget -c https://example.com/file.zip
```

### Recursive Download

**Download website:**

```bash
# Download entire site
wget -r https://example.com

# Limit depth
wget -r -l 2 https://example.com
```

---

## 📡 curl Installation

### Install curl

**Arch/CachyOS:**

```bash
# Install curl
sudo pacman -S curl

# Usually pre-installed
```

**Debian/Ubuntu:**

```bash
sudo apt install curl
```

**Fedora:**

```bash
sudo dnf install curl
```

---

## 🔄 curl Usage

### Download File

**Basic download:**

```bash
# Download file
curl -O https://example.com/file.zip

# Download with name
curl -o myfile.zip https://example.com/file.zip

# Follow redirects
curl -L https://example.com/file.zip
```

### HTTP Requests

**GET request:**

```bash
# GET request
curl https://api.example.com/data

# POST request
curl -X POST -d "data=value" https://api.example.com/endpoint
```

---

## 🔧 Troubleshooting

### Download Errors

**Check connection:**

```bash
# Test connection
ping example.com

# Check URL
curl -I https://example.com
```

---

## 📝 Summary

This guide covered wget and curl installation, file downloads, and HTTP requests for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Network Utilities](Linux-Network-Utilities)** - Network tools
- **[Networking](Linux-Networking)** - Network setup
- **wget**: https://www.gnu.org/software/wget/
- **curl**: https://curl.se/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

