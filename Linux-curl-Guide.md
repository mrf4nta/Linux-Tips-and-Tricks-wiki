# 🌐 Linux curl Guide

Complete beginner-friendly guide to curl on Linux, covering Arch Linux, CachyOS, and other distributions including HTTP requests, file downloads, API interactions, and web data transfer.

---

## 📋 Table of Contents

1. [curl Installation](#curl-installation)
2. [curl Basics](#curl-basics)
3. [HTTP Requests](#http-requests)
4. [File Downloads](#file-downloads)
5. [Troubleshooting](#troubleshooting)

---

## 📦 curl Installation

### Install curl

**Arch/CachyOS:**

```bash
# Install curl
sudo pacman -S curl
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

## 🌐 curl Basics

### Download File

**Basic usage:**

```bash
# Download file
curl -O https://example.com/file.txt

# -O = output (saves with original filename)
```

### Save with Name

**Custom filename:**

```bash
# Save with custom name
curl -o output.txt https://example.com/file.txt

# -o = output (custom filename)
```

---

## 📡 HTTP Requests

### GET Request

**Basic GET:**

```bash
# GET request
curl https://example.com

# Shows page content
```

### POST Request

**Send data:**

```bash
# POST request
curl -X POST -d "data=value" https://example.com/api

# -X = method (HTTP method)
# -d = data (POST data)
```

---

## 📥 File Downloads

### Follow Redirects

**Handle redirects:**

```bash
# Follow redirects
curl -L https://example.com/file

# -L = location (follows redirects)
```

### Resume Download

**Continue download:**

```bash
# Resume interrupted download
curl -C - -O https://example.com/large-file.zip

# -C = continue (resumes from breakpoint)
```

---

## 🔧 Troubleshooting

### curl Not Found

**Check installation:**

```bash
# Check curl
which curl

# Install if missing
sudo pacman -S curl
```

---

## 📝 Summary

This guide covered curl usage, HTTP requests, and file downloads for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[wget Guide](Linux-wget-Guide)** - File downloads
- **[wget and curl Guide](Linux-wget-curl-Guide)** - Combined guide
- **[Network Utilities](Linux-Network-Utilities)** - Network tools
- **curl Documentation**: `man curl`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

