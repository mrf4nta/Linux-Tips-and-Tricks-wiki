# 🌐 Arch Linux Network Utilities Guide

Complete beginner-friendly guide to network utilities on Arch Linux, including network testing, network analysis, and network troubleshooting tools.

---

## 📋 Table of Contents

1. [Network Testing](#network-testing)
2. [Network Analysis](#network-analysis)
3. [Network Tools](#network-tools)
4. [Troubleshooting](#troubleshooting)

---

## 🧪 Network Testing

### ping

**Test connectivity:**

```bash
# Ping host
ping google.com

# Ping with count
ping -c 4 google.com

# Ping with interval
ping -i 2 google.com
```

### traceroute

**Trace route:**

```bash
# Install traceroute
sudo pacman -S traceroute

# Trace route
traceroute google.com

# Or tracepath
tracepath google.com
```

---

## 🔍 Network Analysis

### netstat

**Network statistics:**

```bash
# Install netstat
sudo pacman -S net-tools

# List connections
netstat -tuln

# List processes
netstat -tulnp
```

### ss

**Socket statistics:**

```bash
# List connections
ss -tuln

# List processes
ss -tulnp

# Show established
ss -tn
```

### nmap

**Network scanner:**

```bash
# Install nmap
sudo pacman -S nmap

# Scan host
nmap hostname

# Scan network
nmap 192.168.1.0/24
```

---

## 🛠️ Network Tools

### wireshark

**Network analyzer:**

```bash
# Install Wireshark
sudo pacman -S wireshark-cli wireshark-qt

# Launch
sudo wireshark
```

### tcpdump

**Packet capture:**

```bash
# Install tcpdump
sudo pacman -S tcpdump

# Capture packets
sudo tcpdump -i eth0

# Save to file
sudo tcpdump -i eth0 -w capture.pcap
```

### iperf3

**Bandwidth testing:**

```bash
# Install iperf3
sudo pacman -S iperf3

# Server
iperf3 -s

# Client
iperf3 -c server-ip
```

---

## 🔧 Troubleshooting

### Connection Issues

**Diagnose:**

```bash
# Check interface
ip link show

# Check routing
ip route show

# Check DNS
nslookup google.com
```

### Slow Network

**Analyze:**

```bash
# Check bandwidth
iperf3 -c server

# Check latency
ping -c 10 server

# Check packet loss
ping -c 100 server
```

---

## 📝 Summary

This guide covered network testing, analysis, tools, and troubleshooting.

---

## 🔗 Next Steps

- **[SS Network Troubleshooting](SS-Network-Troubleshooting)** - More on ss
- **[Ping & Traceroute Network Testing](Ping-Traceroute-Network-Testing)** - Network testing
- **ArchWiki Network Utilities**: https://wiki.archlinux.org/title/Network_tools

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

