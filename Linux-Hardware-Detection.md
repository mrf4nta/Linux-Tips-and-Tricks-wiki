# 🔍 Linux Hardware Detection Guide

Complete beginner-friendly guide to hardware detection on Linux, covering Arch Linux, CachyOS, and other distributions including identifying hardware, installing drivers, and troubleshooting hardware issues.

---

## 📋 Table of Contents

1. [Identifying Hardware](#identifying-hardware)
2. [PCI Devices](#pci-devices)
3. [USB Devices](#usb-devices)
4. [Hardware Information Tools](#hardware-information-tools)
5. [Driver Installation](#driver-installation)
6. [CachyOS CHWD Tool](#cachyos-chwd-tool)
7. [Troubleshooting](#troubleshooting)

---

## 🔍 Identifying Hardware

### List All Hardware

**Check hardware:**

```bash
# Install hardware detection tools
sudo pacman -S hwdetect lshw

# Detect hardware
sudo hwdetect

# Or use lshw
sudo lshw -short
```

### CPU Information

**Check CPU:**

```bash
# CPU info
lscpu

# Detailed CPU
cat /proc/cpuinfo

# CPU model
grep "model name" /proc/cpuinfo
```

### Memory Information

**Check RAM:**

```bash
# Memory info
free -h

# Detailed memory
cat /proc/meminfo

# Memory modules
sudo dmidecode -t memory
```

### Disk Information

**Check disks:**

```bash
# List disks
lsblk

# Disk info
sudo fdisk -l

# Disk usage
df -h
```

---

## 🔌 PCI Devices

### List PCI Devices

**Check PCI:**

```bash
# List PCI devices
lspci

# Detailed info
lspci -v

# Kernel drivers
lspci -k
```

### Graphics Card

**Check GPU:**

```bash
# List GPUs
lspci | grep VGA

# Detailed GPU
lspci -k | grep -A 2 VGA
```

---

## 🔌 USB Devices

### List USB Devices

**Check USB:**

```bash
# List USB devices
lsusb

# Detailed info
lsusb -v

# USB tree
lsusb -t
```

---

## 🛠️ Hardware Information Tools

### inxi

**Install inxi:**

```bash
# Arch/CachyOS
sudo pacman -S inxi

# Debian/Ubuntu
sudo apt install inxi

# Fedora
sudo dnf install inxi
```

**Use inxi:**

```bash
# System info
inxi -Fxz

# Hardware summary
inxi -b
```

### hwinfo

**Install hwinfo:**

```bash
# Arch/CachyOS
sudo pacman -S hwinfo

# Debian/Ubuntu
sudo apt install hwinfo

# Fedora
sudo dnf install hwinfo
```

**Use hwinfo:**

```bash
# Full hardware info
sudo hwinfo --short

# Specific hardware
sudo hwinfo --gfxcard
```

---

## 🔧 Driver Installation

### Graphics Drivers

**See [Graphics Drivers](Linux-Graphics-Drivers)** for detailed guide.

### Other Drivers

**Install drivers:**

```bash
# Check what's needed
lspci -k

# Install appropriate drivers
sudo pacman -S driver-package
```

---

## 🛠️ CachyOS CHWD Tool

### What is CHWD?

**CHWD** (CachyOS Hardware Detection) is a CachyOS-specific tool for hardware detection and driver management.

**What it does:**
- **Detects hardware**: Identifies hardware automatically
- **Installs drivers**: Automatically installs correct drivers
- **GPU migration**: Switches between GPUs easily
- **Driver management**: Manages graphics drivers

### Using CHWD

**Detect hardware:**

```bash
# Detect and show hardware
sudo chwd -h

# Auto-detect and install
sudo chwd -h -a
```

**See [CachyOS Tools Guide](CachyOS-Tools-Guide)** and **[CachyOS CHWD GPU Migration](CachyOS-CHWD-GPU-Migration)** for detailed CHWD usage.

---

## 🔧 Troubleshooting

### Hardware Not Detected

**Check kernel messages:**

```bash
# Check dmesg
dmesg | grep -i hardware-name

# Check logs
journalctl -k | grep -i hardware-name
```

### Driver Issues

**Check loaded drivers:**

```bash
# Check modules
lsmod

# Load module
sudo modprobe module-name
```

---

## 📝 Summary

This guide covered hardware detection for Arch Linux, CachyOS, and other distributions, including identification, driver installation, and CachyOS-specific CHWD tool.

---

## 🔗 Next Steps

- **[Graphics Drivers](Linux-Graphics-Drivers)** - GPU setup
- **[Firmware](Linux-Firmware)** - Firmware setup
- **[CachyOS Tools Guide](CachyOS-Tools-Guide)** - CHWD details
- **ArchWiki Hardware Detection**: https://wiki.archlinux.org/title/Hardware_detection

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. CachyOS-specific CHWD tool is highlighted where applicable.*

