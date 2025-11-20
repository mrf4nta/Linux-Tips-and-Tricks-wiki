# 📥 Linux wget Guide

Complete beginner-friendly guide to wget on Linux, covering Arch Linux, CachyOS, and other distributions including file downloads, recursive downloads, and web content retrieval.

---

## 📋 Table of Contents

1. [wget Installation](#wget-installation)
2. [wget Basics](#wget-basics)
3. [File Downloads](#file-downloads)
4. [Recursive Downloads](#recursive-downloads)
5. [Troubleshooting](#troubleshooting)

---

## 📦 wget Installation

### Install wget

**Arch/CachyOS:**

```bash
# Install wget
sudo pacman -S wget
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

## 📥 wget Basics

### Download File

**Basic usage:**

```bash
# Download file
wget https://example.com/file.txt

# Downloads file to current directory
```

### Save with Name

**Custom filename:**

```bash
# Save with custom name
wget -O output.txt https://example.com/file.txt

# -O = output (custom filename)
```

---

## 📂 File Downloads

### Resume Download

**Continue download:**

```bash
# Resume interrupted download
wget -c https://example.com/large-file.zip

# -c = continue (resumes from breakpoint)
```

### Background Download

**Download in background:**

```bash
# Background download
wget -b https://example.com/file.txt

# -b = background (downloads in background)
```

---

## 🔄 Recursive Downloads

### Download Website

**Recursive download:**

```bash
# Download website
wget -r https://example.com

# -r = recursive (downloads entire site)
```

### Limit Depth

**Limit recursion:**

```bash
# Limit depth
wget -r -l 2 https://example.com

# -l = level (max depth: 2)
```

---

## 🔧 Troubleshooting

### wget Not Found

**Check installation:**

```bash
# Check wget
which wget

# Install if missing
sudo pacman -S wget
```

---

## 📝 Summary

This guide covered wget usage, file downloads, and recursive downloads for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[curl Guide](Linux-curl-Guide)** - HTTP requests
- **[wget and curl Guide](Linux-wget-curl-Guide)** - Combined guide
- **[Network Utilities](Linux-Network-Utilities)** - Network tools
- **wget Documentation**: `man wget`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

