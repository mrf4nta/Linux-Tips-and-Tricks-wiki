# 🌐 Linux host Guide

Complete beginner-friendly guide to host on Linux, covering Arch Linux, CachyOS, and other distributions including DNS lookups, domain information, and network queries.

---

## 📋 Table of Contents

1. [host Installation](#host-installation)
2. [host Basics](#host-basics)
3. [DNS Lookups](#dns-lookups)
4. [Query Types](#query-types)
5. [Troubleshooting](#troubleshooting)

---

## 📦 host Installation

### Install host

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

## 🌐 host Basics

### Lookup Domain

**Basic usage:**

```bash
# Lookup domain
host example.com

# Shows IP address
```

### Verbose Output

**Detailed info:**

```bash
# Verbose output
host -v example.com

# -v = verbose (detailed information)
```

---

## 🔍 DNS Lookups

### Query Type

**Specific type:**

```bash
# Query MX records
host -t MX example.com

# -t = type
host -t AAAA example.com

# Query AAAA records
```

### Reverse Lookup

**PTR lookup:**

```bash
# Reverse DNS lookup
host 8.8.8.8

# Shows hostname
```

---

## 📊 Query Types

### All Records

**All information:**

```bash
# All record types
host -a example.com

# -a = all (all record types)
```

### Custom DNS Server

**Use server:**

```bash
# Use specific DNS server
host example.com 8.8.8.8

# Second argument = DNS server
```

---

## 🔧 Troubleshooting

### host Not Found

**Check installation:**

```bash
# Check host
which host

# Install if missing
sudo pacman -S bind
```

---

## 📝 Summary

This guide covered host usage, DNS lookups, and network queries for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[dig Guide](Linux-dig-Guide)** - Advanced DNS queries
- **[nslookup Guide](Linux-nslookup-Guide)** - DNS queries
- **[DNS Servers](Linux-DNS-Servers)** - DNS server setup
- **host Documentation**: `man host`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

