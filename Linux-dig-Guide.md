# 🔍 Linux dig Guide

Complete beginner-friendly guide to dig on Linux, covering Arch Linux, CachyOS, and other distributions including DNS queries, domain information, and network troubleshooting.

---

## 📋 Table of Contents

1. [dig Installation](#dig-installation)
2. [dig Basics](#dig-basics)
3. [DNS Queries](#dns-queries)
4. [Query Types](#query-types)
5. [Troubleshooting](#troubleshooting)

---

## 📦 dig Installation

### Install dig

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

## 🔍 dig Basics

### Query Domain

**Basic usage:**

```bash
# Query domain
dig example.com

# Shows DNS information
```

### Short Output

**Brief output:**

```bash
# Short output
dig +short example.com

# Shows only IP address
```

---

## 📡 DNS Queries

### Query Type

**Specific type:**

```bash
# Query MX records
dig example.com MX

# Query AAAA records
dig example.com AAAA

# Query NS records
dig example.com NS
```

### Custom DNS Server

**Use server:**

```bash
# Use specific DNS server
dig @8.8.8.8 example.com

# @ = DNS server
```

---

## 🔎 Query Types

### Reverse DNS

**PTR lookup:**

```bash
# Reverse DNS lookup
dig -x 8.8.8.8

# -x = reverse lookup
```

### Trace Query

**Trace resolution:**

```bash
# Trace DNS resolution
dig +trace example.com

# Shows full resolution path
```

---

## 🔧 Troubleshooting

### dig Not Found

**Check installation:**

```bash
# Check dig
which dig

# Install if missing
sudo pacman -S bind
```

---

## 📝 Summary

This guide covered dig usage, DNS queries, and network troubleshooting for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[host Guide](Linux-host-Guide)** - DNS lookup
- **[nslookup Guide](Linux-nslookup-Guide)** - DNS queries
- **[DNS Servers](Linux-DNS-Servers)** - DNS server setup
- **dig Documentation**: `man dig`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

