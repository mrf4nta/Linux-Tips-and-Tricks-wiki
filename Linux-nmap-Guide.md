# 🔍 Linux nmap Guide

Complete beginner-friendly guide to nmap on Linux, covering Arch Linux, CachyOS, and other distributions including network scanning, port scanning, and security auditing.

---

## 📋 Table of Contents

1. [nmap Installation](#nmap-installation)
2. [nmap Basics](#nmap-basics)
3. [Port Scanning](#port-scanning)
4. [Network Scanning](#network-scanning)
5. [Advanced Scanning](#advanced-scanning)
6. [Troubleshooting](#troubleshooting)

---

## 📦 nmap Installation

### Install nmap

**Arch/CachyOS:**

```bash
# Install nmap
sudo pacman -S nmap
```

**Debian/Ubuntu:**

```bash
sudo apt install nmap
```

**Fedora:**

```bash
sudo dnf install nmap
```

### Verify Installation

**Check nmap:**

```bash
# Check version
nmap --version

# Check help
nmap --help
```

---

## 🔍 nmap Basics

### Basic Scan

**Scan host:**

```bash
# Scan single host
nmap 192.168.1.1

# Scan hostname
nmap example.com
```

### Scan Network

**Scan range:**

```bash
# Scan IP range
nmap 192.168.1.1-254

# Scan subnet
nmap 192.168.1.0/24
```

---

## 🔌 Port Scanning

### Common Ports

**Scan common ports:**

```bash
# Scan common ports
nmap -F 192.168.1.1

# Fast scan
nmap --top-ports 100 192.168.1.1
```

### All Ports

**Scan all ports:**

```bash
# Scan all ports
nmap -p- 192.168.1.1

# Or
nmap -p 1-65535 192.168.1.1
```

### Specific Ports

**Scan specific:**

```bash
# Scan specific ports
nmap -p 22,80,443 192.168.1.1

# Scan port range
nmap -p 20-100 192.168.1.1
```

---

## 🌐 Network Scanning

### Service Detection

**Detect services:**

```bash
# Detect services
nmap -sV 192.168.1.1

# Version detection
nmap -sV -p 22,80 192.168.1.1
```

### OS Detection

**Detect OS:**

```bash
# OS detection
nmap -O 192.168.1.1

# Requires root
sudo nmap -O 192.168.1.1
```

---

## ⚡ Advanced Scanning

### Stealth Scan

**Stealth scanning:**

```bash
# SYN scan (stealth)
sudo nmap -sS 192.168.1.1

# TCP scan
sudo nmap -sT 192.168.1.1
```

### Aggressive Scan

**Comprehensive scan:**

```bash
# Aggressive scan
sudo nmap -A 192.168.1.1

# Includes OS, version, scripts
```

---

## 🔧 Troubleshooting

### Permission Errors

**Use sudo:**

```bash
# Some scans require root
sudo nmap -sS 192.168.1.1

# Or use TCP scan
nmap -sT 192.168.1.1
```

---

## 📝 Summary

This guide covered nmap installation, network scanning, and port scanning for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Network Utilities](Linux-Network-Utilities)** - Network tools
- **[SSH Configuration](Linux-SSH-Configuration)** - SSH setup
- **[Security Configuration](Linux-Security-Configuration)** - Security
- **nmap**: https://nmap.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

