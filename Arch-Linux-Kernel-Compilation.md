# 🔨 Arch Linux Kernel Compilation Guide

Complete beginner-friendly guide to kernel compilation on Arch Linux, including downloading kernel source, configuring, compiling, and installing custom kernels.

---

## 📋 Table of Contents

1. [Preparing for Compilation](#preparing-for-compilation)
2. [Downloading Source](#downloading-source)
3. [Configuring Kernel](#configuring-kernel)
4. [Compiling Kernel](#compiling-kernel)
5. [Installing Kernel](#installing-kernel)

---

## 🛠️ Preparing for Compilation

### Install Tools

**Install build tools:**

```bash
# Install base-devel
sudo pacman -S base-devel

# Install kernel build tools
sudo pacman -S linux-headers
```

---

## 📥 Downloading Source

### Get Kernel Source

**Download source:**

```bash
# Get kernel source
asp update linux
asp checkout linux

# Or download from kernel.org
wget https://www.kernel.org/pub/linux/kernel/v6.x/linux-6.1.tar.xz
tar xf linux-6.1.tar.xz
cd linux-6.1
```

---

## ⚙️ Configuring Kernel

### Kernel Configuration

**Configure kernel:**

```bash
# Copy existing config
cp /proc/config.gz .
gunzip config.gz
cp config .config

# Or use defaults
make defconfig

# Configure
make menuconfig

# Or use Arch config
zcat /proc/config.gz > .config
make olddefconfig
```

---

## 🔨 Compiling Kernel

### Build Kernel

**Compile:**

```bash
# Get number of CPUs
nproc

# Compile (use all CPUs)
make -j$(nproc)

# Build modules
make modules

# Install modules
sudo make modules_install
```

---

## 📦 Installing Kernel

### Install Kernel

**Install:**

```bash
# Copy kernel
sudo cp arch/x86/boot/bzImage /boot/vmlinuz-linux-custom

# Update bootloader
sudo grub-mkconfig -o /boot/grub/grub.cfg

# Or systemd-boot
sudo cp arch/x86/boot/bzImage /boot/EFI/arch/vmlinuz-linux-custom
```

---

## 📝 Summary

This guide covered kernel compilation preparation, source download, configuration, compilation, and installation.

---

## 🔗 Next Steps

- **[Arch Linux Kernel Management](Arch-Linux-Kernel-Management)** - Kernel management
- **[Arch Linux Bootloader Configuration](Arch-Linux-Bootloader-Configuration)** - Bootloader
- **ArchWiki Kernel Compilation**: https://wiki.archlinux.org/title/Kernel#Compilation

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

