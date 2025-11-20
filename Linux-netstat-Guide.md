# 🌐 Linux netstat Guide

Complete beginner-friendly guide to netstat on Linux, covering Arch Linux, CachyOS, and other distributions including network connections, listening ports, and network statistics.

---

## 📋 Table of Contents

1. [netstat Installation](#netstat-installation)
2. [netstat Basics](#netstat-basics)
3. [Viewing Connections](#viewing-connections)
4. [Network Statistics](#network-statistics)
5. [Troubleshooting](#troubleshooting)

---

## 📦 netstat Installation

### Install netstat

**Arch/CachyOS:**

```bash
# Install net-tools (includes netstat)
sudo pacman -S net-tools

# Note: ss is modern replacement
```

**Debian/Ubuntu:**

```bash
sudo apt install net-tools
```

**Fedora:**

```bash
sudo dnf install net-tools
```

### Verify Installation

**Check netstat:**

```bash
# Check version
netstat --version

# Check help
netstat --help
```

---

## 🔍 netstat Basics

### List Connections

**View connections:**

```bash
# List all connections
netstat -a

# List TCP connections
netstat -at

# List UDP connections
netstat -au
```

### Listening Ports

**View listeners:**

```bash
# List listening ports
netstat -l

# TCP listeners
netstat -lt

# UDP listeners
netstat -lu
```

---

## 📊 Viewing Connections

### Established Connections

**Active connections:**

```bash
# Established connections
netstat -tn

# With process info
netstat -tnp

# Show hostnames
netstat -tn
```

### Connection States

**Filter by state:**

```bash
# Listening
netstat -ln

# Established
netstat -tn | grep ESTABLISHED

# All states
netstat -a
```

---

## 📈 Network Statistics

### Interface Statistics

**Network stats:**

```bash
# Interface statistics
netstat -i

# Extended stats
netstat -ie

# Statistics by protocol
netstat -s
```

### Routing Table

**View routes:**

```bash
# Routing table
netstat -r

# With hostnames
netstat -rn
```

---

## 🔧 Troubleshooting

### netstat Not Found

**Install net-tools:**

```bash
# Install net-tools
sudo pacman -S net-tools

# Or use ss (modern replacement)
ss -tuln
```

---

## 📝 Summary

This guide covered netstat installation, network connection viewing, and statistics for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[SS Network Troubleshooting](SS-Network-Troubleshooting)** - Modern ss tool
- **[Network Utilities](Linux-Network-Utilities)** - Network tools
- **[Networking](Linux-Networking)** - Network setup
- **netstat Documentation**: `man netstat`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

