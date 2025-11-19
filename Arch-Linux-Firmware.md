# 🔧 Arch Linux Firmware Guide

Complete beginner-friendly guide to firmware on Arch Linux, including firmware installation, updates, and hardware firmware management.

---

## 📋 Table of Contents

1. [Understanding Firmware](#understanding-firmware)
2. [Installing Firmware](#installing-firmware)
3. [Firmware Updates](#firmware-updates)
4. [Hardware-Specific Firmware](#hardware-specific-firmware)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Firmware

### What is Firmware?

**Firmware** is low-level software for hardware devices.

**Types:**
- CPU microcode
- GPU firmware
- Network card firmware
- Storage firmware

---

## 📦 Installing Firmware

### Install Base Firmware

**Install firmware:**

```bash
# Install linux-firmware
sudo pacman -S linux-firmware

# This includes most hardware firmware
```

### CPU Microcode

**Install microcode:**

```bash
# Intel microcode
sudo pacman -S intel-ucode

# AMD microcode
sudo pacman -S amd-ucode

# Update bootloader after install
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

---

## 🔄 Firmware Updates

### Update Firmware

**Update packages:**

```bash
# Update firmware
sudo pacman -Syu linux-firmware

# Update microcode
sudo pacman -Syu intel-ucode
```

### Check Firmware Version

**Check versions:**

```bash
# Check loaded microcode
dmesg | grep microcode

# Check firmware files
ls /lib/firmware/
```

---

## 🖥️ Hardware-Specific Firmware

### Graphics Firmware

**GPU firmware:**

```bash
# NVIDIA firmware (included in driver)
sudo pacman -S nvidia

# AMD firmware (included in linux-firmware)
sudo pacman -S linux-firmware
```

### Network Firmware

**Network card firmware:**

```bash
# Install additional network firmware
sudo pacman -S linux-firmware

# Check firmware
ls /lib/firmware/ | grep -i network
```

### Storage Firmware

**Storage firmware:**

```bash
# Usually in linux-firmware
# Check for specific firmware
ls /lib/firmware/ | grep -i storage
```

---

## 🔧 Troubleshooting

### Missing Firmware

**Check logs:**

```bash
# Check for missing firmware
dmesg | grep -i firmware

# Install specific firmware
sudo pacman -S firmware-package-name
```

### Firmware Errors

**Check firmware:**

```bash
# Check loaded firmware
dmesg | grep -i firmware

# Check firmware files
ls -la /lib/firmware/
```

---

## 📝 Summary

This guide covered firmware installation, updates, hardware-specific firmware, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Hardware Detection](Arch-Linux-Hardware-Detection)** - Hardware detection
- **[Arch Linux Graphics Drivers](Arch-Linux-Graphics-Drivers)** - GPU setup
- **ArchWiki Firmware**: https://wiki.archlinux.org/title/Firmware

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

