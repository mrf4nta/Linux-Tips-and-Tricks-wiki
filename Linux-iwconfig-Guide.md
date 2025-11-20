# 📡 Linux iwconfig Guide

Complete beginner-friendly guide to iwconfig on Linux, covering Arch Linux, CachyOS, and other distributions including wireless interface configuration, WiFi setup, and wireless network management.

---

## 📋 Table of Contents

1. [Understanding iwconfig](#understanding-iwconfig)
2. [iwconfig Installation](#iwconfig-installation)
3. [iwconfig Basics](#iwconfig-basics)
4. [Wireless Configuration](#wireless-configuration)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding iwconfig

### What is iwconfig?

**iwconfig** configures wireless interfaces.

**Uses:**
- **Configure WiFi**: Set up wireless interfaces
- **View wireless info**: Show wireless information
- **Wireless settings**: Configure wireless settings
- **Network setup**: Set up wireless networks

**Note:** Modern alternative is `iw` command.

---

## 📦 iwconfig Installation

### Install iwconfig

**Arch/CachyOS:**

```bash
# Install wireless_tools
sudo pacman -S wireless_tools
```

**Debian/Ubuntu:**

```bash
sudo apt install wireless-tools
```

**Fedora:**

```bash
sudo dnf install wireless-tools
```

---

## 📡 iwconfig Basics

### View Interfaces

**Basic usage:**

```bash
# View wireless interfaces
iwconfig

# Shows wireless interface information
```

### Specific Interface

**Interface info:**

```bash
# Specific interface
iwconfig wlan0

# Shows wireless information
```

---

## 📶 Wireless Configuration

### Set ESSID

**Connect to network:**

```bash
# Set network name
sudo iwconfig wlan0 essid "NetworkName"

# Connects to network
```

### Set Channel

**Configure channel:**

```bash
# Set channel
sudo iwconfig wlan0 channel 6

# Sets WiFi channel
```

---

## 🔧 Troubleshooting

### iwconfig Not Found

**Check installation:**

```bash
# Check iwconfig
which iwconfig

# Install if missing
sudo pacman -S wireless_tools
```

---

## 📝 Summary

This guide covered iwconfig usage, wireless configuration, and WiFi setup for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[iw Guide](Linux-iw-Guide)** - Modern wireless tool
- **[Networking](Linux-Networking)** - Network setup
- **[nmcli Guide](Linux-nmcli-Guide)** - NetworkManager CLI
- **iwconfig Documentation**: `man iwconfig`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

