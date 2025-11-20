# 📡 Linux Wireshark Guide

Complete beginner-friendly guide to Wireshark on Linux, covering Arch Linux, CachyOS, and other distributions including network packet analysis, traffic inspection, and network debugging.

---

## 📋 Table of Contents

1. [Wireshark Installation](#wireshark-installation)
2. [Wireshark Basics](#wireshark-basics)
3. [Capturing Packets](#capturing-packets)
4. [Analyzing Packets](#analyzing-packets)
5. [Troubleshooting](#troubleshooting)

---

## 📦 Wireshark Installation

### Install Wireshark

**Arch/CachyOS:**

```bash
# Install Wireshark
sudo pacman -S wireshark-qt

# Or CLI version
sudo pacman -S wireshark-cli
```

**Debian/Ubuntu:**

```bash
sudo apt install wireshark
```

**Fedora:**

```bash
sudo dnf install wireshark
```

### Setup Permissions

**Configure permissions:**

```bash
# Add user to wireshark group
sudo usermod -aG wireshark $USER

# Log out and back in
```

---

## 🖥️ Wireshark Basics

### Launch Wireshark

**Start Wireshark:**

```bash
# Launch GUI
wireshark

# Or CLI
tshark
```

### Interface

**Wireshark display:**

- **Top**: Menu and toolbar
- **Middle**: Packet list
- **Bottom**: Packet details

---

## 📡 Capturing Packets

### Start Capture

**Capture packets:**

1. **Select** interface
2. **Click** Start
3. **View** packets in real-time
4. **Stop** when done

### Capture Options

**Configure capture:**

- **Interface**: Select network interface
- **Filter**: Apply capture filter
- **Options**: Set capture options

---

## 🔍 Analyzing Packets

### Packet Details

**View packet:**

1. **Select** packet
2. **View** details in middle panel
3. **Inspect** hex dump in bottom panel

### Filters

**Display filters:**

```
# Filter by IP
ip.addr == 192.168.1.1

# Filter by port
tcp.port == 80

# Filter by protocol
http
```

---

## 🔧 Troubleshooting

### Cannot Capture

**Fix permissions:**

```bash
# Add to wireshark group
sudo usermod -aG wireshark $USER

# Log out and back in

# Or use sudo
sudo wireshark
```

---

## 📝 Summary

This guide covered Wireshark installation, packet capture, and network analysis for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[tcpdump Guide](Linux-tcpdump-Guide)** - Command-line capture
- **[Network Utilities](Linux-Network-Utilities)** - Network tools
- **[Networking](Linux-Networking)** - Network setup
- **Wireshark**: https://www.wireshark.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

