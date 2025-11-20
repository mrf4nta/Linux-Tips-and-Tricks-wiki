# 🔍 Linux nslookup Guide

Complete beginner-friendly guide to nslookup on Linux, covering Arch Linux, CachyOS, and other distributions including DNS queries, domain lookups, and network troubleshooting.

---

## 📋 Table of Contents

1. [nslookup Installation](#nslookup-installation)
2. [nslookup Basics](#nslookup-basics)
3. [DNS Queries](#dns-queries)
4. [Interactive Mode](#interactive-mode)
5. [Troubleshooting](#troubleshooting)

---

## 📦 nslookup Installation

### Install nslookup

**Arch/CachyOS:**

```bash
# Install bind-tools
sudo pacman -S bind
```

**Debian/Ubuntu:**

```bash
sudo apt install dnsutils
```

**Fedora:**

```bash
sudo dnf install bind-utils
```

---

## 🔍 nslookup Basics

### Lookup Domain

**Basic usage:**

```bash
# Lookup domain
nslookup example.com

# Shows DNS information
```

### Query IP

**IP lookup:**

```bash
# Lookup IP
nslookup 8.8.8.8

# Reverse DNS lookup
```

---

## 📡 DNS Queries

### Query Type

**Specific type:**

```bash
# Query MX records
nslookup -type=MX example.com

# Query AAAA records
nslookup -type=AAAA example.com
```

### Custom DNS Server

**Use server:**

```bash
# Use specific DNS server
nslookup example.com 8.8.8.8

# Second argument = DNS server
```

---

## 💻 Interactive Mode

### Start Interactive

**Interactive mode:**

```bash
# Start interactive
nslookup

# Then type commands:
# > example.com
# > set type=MX
# > example.com
# > exit
```

### Interactive Commands

**Commands:**

```bash
# In nslookup:
# > set type=MX
# > example.com
# > server 8.8.8.8
# > example.com
```

---

## 🔧 Troubleshooting

### nslookup Not Found

**Check installation:**

```bash
# Check nslookup
which nslookup

# Install if missing
sudo pacman -S bind
```

---

## 📝 Summary

This guide covered nslookup usage, DNS queries, and network troubleshooting for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[dig Guide](Linux-dig-Guide)** - Advanced DNS queries
- **[host Guide](Linux-host-Guide)** - DNS lookup
- **[DNS Servers](Linux-DNS-Servers)** - DNS server setup
- **nslookup Documentation**: `man nslookup`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

