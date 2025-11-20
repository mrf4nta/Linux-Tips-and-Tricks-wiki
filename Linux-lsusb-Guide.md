# 🔌 Linux lsusb Guide

Complete beginner-friendly guide to lsusb on Linux, covering Arch Linux, CachyOS, and other distributions including listing USB devices, USB device information, and hardware detection.

---

## 📋 Table of Contents

1. [Understanding lsusb](#understanding-lsusb)
2. [lsusb Installation](#lsusb-installation)
3. [lsusb Basics](#lsusb-basics)
4. [USB Device Information](#usb-device-information)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding lsusb

### What is lsusb?

**lsusb** lists USB devices.

**Uses:**
- **List USB devices**: Show connected USB devices
- **Device information**: Get USB device details
- **Hardware detection**: Detect USB hardware
- **Troubleshooting**: Troubleshoot USB issues

**Why it matters:**
- **Hardware detection**: See USB devices
- **Troubleshooting**: Debug USB problems
- **Device management**: Manage USB devices

---

## 📦 lsusb Installation

### Install lsusb

**Arch/CachyOS:**

```bash
# Install usbutils
sudo pacman -S usbutils
```

**Debian/Ubuntu:**

```bash
sudo apt install usbutils
```

**Fedora:**

```bash
sudo dnf install usbutils
```

---

## 🔌 lsusb Basics

### List Devices

**Basic usage:**

```bash
# List all USB devices
lsusb

# Shows device list
```

### Verbose Output

**Detailed information:**

```bash
# Verbose output
lsusb -v

# -v = verbose (detailed info)
```

---

## 📊 USB Device Information

### Tree View

**Hierarchical view:**

```bash
# Tree format
lsusb -t

# Shows USB bus tree
```

### Specific Device

**Device details:**

```bash
# Specific device
lsusb -d vendor:product

# -d = device (vendor:product ID)
```

---

## 🔧 Troubleshooting

### lsusb Not Found

**Check installation:**

```bash
# Check lsusb
which lsusb

# Install if missing
sudo pacman -S usbutils
```

---

## 📝 Summary

This guide covered lsusb usage, USB device listing, and hardware detection for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[lspci Guide](Linux-lspci-Guide)** - List PCI devices
- **[Hardware Detection](Linux-Hardware-Detection)** - Hardware detection
- **lsusb Documentation**: `man lsusb`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

