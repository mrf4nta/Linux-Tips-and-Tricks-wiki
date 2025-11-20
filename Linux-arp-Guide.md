# 🌐 Linux arp Guide

Complete beginner-friendly guide to arp on Linux, covering Arch Linux, CachyOS, and other distributions including ARP table management, MAC address resolution, and network troubleshooting.

---

## 📋 Table of Contents

1. [Understanding arp](#understanding-arp)
2. [arp Basics](#arp-basics)
3. [ARP Table Management](#arp-table-management)
4. [Network Troubleshooting](#network-troubleshooting)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding arp

### What is arp?

**arp** (Address Resolution Protocol) manages ARP table.

**Uses:**
- **View ARP table**: See MAC address mappings
- **Manage entries**: Add/remove ARP entries
- **Network troubleshooting**: Troubleshoot network
- **MAC resolution**: Resolve IP to MAC

**Why it matters:**
- **Network debugging**: Debug network issues
- **MAC addresses**: See MAC address mappings
- **Network management**: Manage network layer

---

## 🌐 arp Basics

### View ARP Table

**Basic usage:**

```bash
# View ARP table
arp -a

# Shows all ARP entries
```

### Specific Host

**Host entry:**

```bash
# Specific host
arp 192.168.1.1

# Shows entry for IP
```

---

## 🔧 ARP Table Management

### Add Entry

**Add ARP entry:**

```bash
# Add static entry
sudo arp -s 192.168.1.1 aa:bb:cc:dd:ee:ff

# -s = set (static entry)
```

### Delete Entry

**Remove entry:**

```bash
# Delete entry
sudo arp -d 192.168.1.1

# -d = delete (removes entry)
```

---

## 🔍 Network Troubleshooting

### Clear ARP Cache

**Flush cache:**

```bash
# Clear all entries
sudo ip -s -s neigh flush all

# Or use arp
sudo arp -d -a
```

---

## 🔧 Troubleshooting

### arp Not Found

**Check installation:**

```bash
# Check arp
which arp

# Usually in net-tools
# Install if missing
sudo pacman -S net-tools
```

---

## 📝 Summary

This guide covered arp usage, ARP table management, and network troubleshooting for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[ip Guide](IP-Network-Interface)** - Modern network tool
- **[Networking](Linux-Networking)** - Network setup
- **arp Documentation**: `man arp`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

