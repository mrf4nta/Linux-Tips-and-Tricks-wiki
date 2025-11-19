# 🌉 Linux Network Bridges Guide

Complete beginner-friendly guide to network bridges on Linux, covering Arch Linux, CachyOS, and other distributions including bridge creation, bridge configuration, and bridge management.

---

## 📋 Table of Contents

1. [Understanding Bridges](#understanding-bridges)
2. [Creating Bridges](#creating-bridges)
3. [Bridge Configuration](#bridge-configuration)
4. [Bridge Management](#bridge-management)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Bridges

### What is a Bridge?

**Network bridge** connects multiple network segments at layer 2 (data link layer).

**Common uses:**
- Virtualization (connecting VMs to network)
- Network segmentation
- Combining multiple interfaces

**How it works:**
- Acts like a switch
- Forwards traffic between interfaces
- Transparent to network layer

---

## 🔨 Creating Bridges

### Create Bridge

**Using ip command:**

```bash
# Create bridge
sudo ip link add name br0 type bridge

# Bring up bridge
sudo ip link set br0 up
```

**Using systemd-networkd:**

```bash
# Create bridge config
sudo vim /etc/systemd/network/br0.netdev
```

**Add:**

```
[NetDev]
Name=br0
Kind=bridge
```

### Install Bridge Utils

**Install tools:**

```bash
# Arch/CachyOS
sudo pacman -S bridge-utils

# Debian/Ubuntu
sudo apt install bridge-utils

# Fedora
sudo dnf install bridge-utils
```

---

## ⚙️ Bridge Configuration

### Configure Bridge

**Using systemd-networkd:**

```bash
# Create network config
sudo vim /etc/systemd/network/br0.network
```

**Add:**

```
[Match]
Name=br0

[Network]
DHCP=yes
# Or static IP
# Address=192.168.1.100/24
# Gateway=192.168.1.1
```

### Add Interface

**Add to bridge:**

```bash
# Add interface
sudo ip link set eth0 master br0

# Or in config
sudo vim /etc/systemd/network/eth0.network
```

**Add:**

```
[Match]
Name=eth0

[Network]
Bridge=br0
```

### Remove Interface

**Remove from bridge:**

```bash
# Remove interface
sudo ip link set eth0 nomaster
```

---

## 📊 Bridge Management

### Bridge Status

**Check bridge:**

```bash
# List bridges
ip link show type bridge

# Show bridge info
bridge link show

# Show bridge details
ip link show br0
```

### Bridge Statistics

**View stats:**

```bash
# Show bridge stats
bridge -s link show

# Show forwarding database
bridge fdb show
```

---

## 🔧 Troubleshooting

### Bridge Not Working

**Check status:**

```bash
# Check bridge
ip link show br0

# Check interfaces
ip link show master br0

# Check bridge state
bridge link show
```

### Interface Not Added

**Verify:**

```bash
# Check interface
ip link show eth0

# Check bridge membership
bridge link show

# Re-add if needed
sudo ip link set eth0 master br0
```

---

## 📝 Summary

This guide covered network bridges for Arch Linux, CachyOS, and other distributions, including creation, configuration, and management.

---

## 🔗 Next Steps

- **[Networking](Linux-Networking)** - Network setup
- **[Virtualization](Linux-Virtualization)** - Virtualization
- **ArchWiki Network Bridges**: https://wiki.archlinux.org/title/Network_bridge

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

