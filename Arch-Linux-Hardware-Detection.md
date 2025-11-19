# 🔍 Arch Linux Hardware Detection Guide

Complete beginner-friendly guide to hardware detection on Arch Linux, including identifying hardware, installing drivers, and troubleshooting hardware issues.

---

## 📋 Table of Contents

1. [Identifying Hardware](#identifying-hardware)
2. [PCI Devices](#pci-devices)
3. [USB Devices](#usb-devices)
4. [Hardware Information Tools](#hardware-information-tools)
5. [Driver Installation](#driver-installation)
6. [Troubleshooting](#troubleshooting)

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

## 🖥️ PCI Devices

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

### Graphics Cards

**Check GPUs:**

```bash
# Graphics cards
lspci | grep VGA

# Detailed GPU
lspci -v | grep -A 10 VGA

# NVIDIA
nvidia-smi

# AMD
glxinfo | grep "OpenGL renderer"
```

### Network Cards

**Check network:**

```bash
# Network cards
lspci | grep -i network

# Or ethernet
lspci | grep -i ethernet

# Wireless
lspci | grep -i wireless
```

---

## 🔌 USB Devices

### List USB Devices

**Check USB:**

```bash
# List USB devices
lsusb

# Detailed USB
lsusb -v

# USB tree
lsusb -t
```

### USB Device Information

**Get USB info:**

```bash
# USB device details
udevadm info /dev/sdb

# USB attributes
udevadm info -a -n /dev/sdb
```

---

## 🛠️ Hardware Information Tools

### inxi

**Install inxi:**

```bash
# Install inxi
sudo pacman -S inxi

# Full system info
inxi -F

# Graphics info
inxi -G

# Network info
inxi -N
```

### neofetch

**Install neofetch:**

```bash
# Install neofetch
sudo pacman -S neofetch

# Display system info
neofetch
```

### hardinfo

**Install hardinfo:**

```bash
# Install hardinfo
sudo pacman -S hardinfo

# Launch GUI
hardinfo
```

### dmidecode

**Install dmidecode:**

```bash
# Install dmidecode
sudo pacman -S dmidecode

# System info
sudo dmidecode -t system

# BIOS info
sudo dmidecode -t bios
```

---

## 💿 Driver Installation

### Automatic Detection

**Use chwd (CachyOS):**

```bash
# If on CachyOS
chwd -a
```

### Manual Driver Installation

**Graphics drivers:**

```bash
# NVIDIA
sudo pacman -S nvidia

# AMD
sudo pacman -S mesa xf86-video-amdgpu

# Intel
sudo pacman -S mesa xf86-video-intel
```

### Network Drivers

**Network drivers:**

```bash
# Check loaded modules
lsmod | grep -i network

# Install drivers
sudo pacman -S network-driver-package
```

---

## 🔧 Troubleshooting

### Hardware Not Detected

**Check kernel messages:**

```bash
# Check dmesg
dmesg | grep -i error

# Check journal
journalctl -k | grep -i error
```

### Driver Issues

**Check modules:**

```bash
# List loaded modules
lsmod

# Check module info
modinfo module-name

# Load module
sudo modprobe module-name
```

### USB Issues

**Troubleshoot USB:**

```bash
# Check USB
lsusb

# Check kernel messages
dmesg | grep -i usb

# Check permissions
ls -l /dev/ttyUSB*
```

---

## 📝 Summary

This guide covered hardware detection, PCI/USB devices, information tools, driver installation, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Graphics Drivers](Arch-Linux-Graphics-Drivers)** - GPU setup
- **[Arch Linux Hardware Configuration](Arch-Linux-Hardware-Configuration)** - More hardware
- **ArchWiki Hardware**: https://wiki.archlinux.org/title/Hardware

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

