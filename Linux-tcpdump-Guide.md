# 📡 Linux tcpdump Guide

Complete beginner-friendly guide to tcpdump on Linux, covering Arch Linux, CachyOS, and other distributions including network packet capture, traffic analysis, and network debugging.

---

## 📋 Table of Contents

1. [tcpdump Installation](#tcpdump-installation)
2. [tcpdump Basics](#tcpdump-basics)
3. [Packet Capture](#packet-capture)
4. [Filtering](#filtering)
5. [Troubleshooting](#troubleshooting)

---

## 📦 tcpdump Installation

### Install tcpdump

**Arch/CachyOS:**

```bash
# Install tcpdump
sudo pacman -S tcpdump
```

**Debian/Ubuntu:**

```bash
sudo apt install tcpdump
```

**Fedora:**

```bash
sudo dnf install tcpdump
```

### Verify Installation

**Check tcpdump:**

```bash
# Check version
tcpdump --version

# Check help
tcpdump --help
```

---

## 📡 tcpdump Basics

### List Interfaces

**View interfaces:**

```bash
# List interfaces
tcpdump -D

# Or
ip link show
```

### Basic Capture

**Capture packets:**

```bash
# Capture on interface
sudo tcpdump -i eth0

# Capture on any interface
sudo tcpdump -i any
```

---

## 📦 Packet Capture

### Save to File

**Save packets:**

```bash
# Save to file
sudo tcpdump -i eth0 -w capture.pcap

# Read from file
tcpdump -r capture.pcap
```

### Limit Packets

**Limit capture:**

```bash
# Capture 100 packets
sudo tcpdump -i eth0 -c 100

# Save and limit
sudo tcpdump -i eth0 -w capture.pcap -c 100
```

---

## 🔍 Filtering

### Filter by Host

**Filter traffic:**

```bash
# Filter by host
sudo tcpdump -i eth0 host 192.168.1.1

# Filter by source
sudo tcpdump -i eth0 src host 192.168.1.1

# Filter by destination
sudo tcpdump -i eth0 dst host 192.168.1.1
```

### Filter by Port

**Port filtering:**

```bash
# Filter by port
sudo tcpdump -i eth0 port 80

# Filter by port range
sudo tcpdump -i eth0 portrange 20-100
```

### Filter by Protocol

**Protocol filtering:**

```bash
# Filter TCP
sudo tcpdump -i eth0 tcp

# Filter UDP
sudo tcpdump -i eth0 udp

# Filter ICMP
sudo tcpdump -i eth0 icmp
```

---

## 🔧 Troubleshooting

### Permission Errors

**Use sudo:**

```bash
# tcpdump requires root
sudo tcpdump -i eth0

# Or add user to group
sudo usermod -aG wireshark $USER
```

---

## 📝 Summary

This guide covered tcpdump installation, packet capture, and network analysis for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Network Utilities](Linux-Network-Utilities)** - Network tools
- **[nmap Guide](Linux-nmap-Guide)** - Network scanning
- **[Networking](Linux-Networking)** - Network setup
- **tcpdump Documentation**: `man tcpdump`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

