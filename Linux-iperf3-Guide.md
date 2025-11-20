# 📊 Linux iperf3 Guide

Complete beginner-friendly guide to iperf3 on Linux, covering Arch Linux, CachyOS, and other distributions including network performance testing, bandwidth measurement, and network diagnostics.

---

## 📋 Table of Contents

1. [iperf3 Installation](#iperf3-installation)
2. [iperf3 Basics](#iperf3-basics)
3. [Server Mode](#server-mode)
4. [Client Mode](#client-mode)
5. [Performance Testing](#performance-testing)
6. [Troubleshooting](#troubleshooting)

---

## 📦 iperf3 Installation

### Install iperf3

**Arch/CachyOS:**

```bash
# Install iperf3
sudo pacman -S iperf3
```

**Debian/Ubuntu:**

```bash
sudo apt install iperf3
```

**Fedora:**

```bash
sudo dnf install iperf3
```

### Verify Installation

**Check iperf3:**

```bash
# Check version
iperf3 --version

# Check help
iperf3 --help
```

---

## 🖥️ iperf3 Basics

### Server Mode

**Start server:**

```bash
# Start server
iperf3 -s

# On specific port
iperf3 -s -p 5201
```

### Client Mode

**Connect to server:**

```bash
# Connect to server
iperf3 -c server-ip

# On specific port
iperf3 -c server-ip -p 5201
```

---

## 📡 Server Mode

### Basic Server

**Start server:**

```bash
# Default server
iperf3 -s

# Server on port 5201
iperf3 -s -p 5201

# Server with JSON output
iperf3 -s -J
```

### Server Options

**Advanced options:**

```bash
# Server with interval
iperf3 -s -i 1

# Server with one connection
iperf3 -s -1
```

---

## 💻 Client Mode

### Basic Client

**Test connection:**

```bash
# Basic test
iperf3 -c server-ip

# Test duration
iperf3 -c server-ip -t 60

# Test bandwidth
iperf3 -c server-ip -b 100M
```

### Client Options

**Advanced options:**

```bash
# Parallel streams
iperf3 -c server-ip -P 4

# Reverse test (server sends)
iperf3 -c server-ip -R

# UDP test
iperf3 -c server-ip -u
```

---

## 📊 Performance Testing

### Bandwidth Test

**Measure bandwidth:**

```bash
# Server
iperf3 -s

# Client (on another machine)
iperf3 -c server-ip -t 60
```

### Throughput Test

**Test throughput:**

```bash
# Multiple streams
iperf3 -c server-ip -P 8

# Bidirectional
iperf3 -c server-ip --bidir
```

---

## 🔧 Troubleshooting

### Connection Errors

**Check network:**

```bash
# Test connectivity
ping server-ip

# Check firewall
sudo firewall-cmd --list-all

# Check iperf3 service
systemctl status iperf3
```

---

## 📝 Summary

This guide covered iperf3 installation, network testing, and performance measurement for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Network Utilities](Linux-Network-Utilities)** - Network tools
- **[Networking](Linux-Networking)** - Network setup
- **iperf3**: https://iperf.fr/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

