# ⚡ Arch Linux Performance Tuning Guide

Complete beginner-friendly guide to performance tuning on Arch Linux, including CPU optimization, memory management, I/O optimization, and system tweaks.

---

## 📋 Table of Contents

1. [CPU Optimization](#cpu-optimization)
2. [Memory Management](#memory-management)
3. [I/O Optimization](#io-optimization)
4. [Kernel Parameters](#kernel-parameters)
5. [System Tweaks](#system-tweaks)

---

## 🚀 CPU Optimization

### CPU Governor

**Set governor:**

```bash
# Install cpupower
sudo pacman -S cpupower

# Set performance
sudo cpupower frequency-set -g performance

# Set ondemand
sudo cpupower frequency-set -g ondemand
```

### CPU Affinity

**Set affinity:**

```bash
# Set CPU affinity
taskset -c 0,1 command
```

---

## 💾 Memory Management

### Swappiness

**Configure swappiness:**

```bash
# Check current
cat /proc/sys/vm/swappiness

# Set swappiness
echo 10 | sudo tee /proc/sys/vm/swappiness

# Make permanent
echo "vm.swappiness=10" | sudo tee -a /etc/sysctl.d/99-sysctl.conf
```

### Transparent Huge Pages

**Configure THP:**

```bash
# Disable THP
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
```

---

## 💿 I/O Optimization

### I/O Scheduler

**Set scheduler:**

```bash
# Check scheduler
cat /sys/block/sda/queue/scheduler

# Set scheduler
echo bfq | sudo tee /sys/block/sda/queue/scheduler
```

### SSD Optimization

**Optimize SSD:**

```bash
# Enable TRIM
sudo systemctl enable fstrim.timer
sudo systemctl start fstrim.timer

# Mount with noatime
# Edit fstab
sudo vim /etc/fstab
# Add: noatime
```

---

## ⚙️ Kernel Parameters

### Edit GRUB

**Add parameters:**

```bash
# Edit GRUB
sudo vim /etc/default/grub
```

**Add:**

```
GRUB_CMDLINE_LINUX_DEFAULT="... mitigations=off"
```

**Regenerate:**

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

---

## 🔧 System Tweaks

### Disable Services

**Disable unnecessary:**

```bash
# List services
systemctl list-unit-files --type=service

# Disable service
sudo systemctl disable service-name
```

### Optimize Boot

**Analyze boot:**

```bash
# Analyze boot time
systemd-analyze

# Detailed
systemd-analyze blame
```

---

## 📝 Summary

This guide covered CPU, memory, I/O optimization, kernel parameters, and system tweaks.

---

## 🔗 Next Steps

- **[Arch Linux System Configuration](Arch-Linux-System-Configuration)** - System setup
- **[Arch Linux Kernel Management](Arch-Linux-Kernel-Management)** - Kernel
- **ArchWiki Performance**: https://wiki.archlinux.org/title/Improving_performance

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

