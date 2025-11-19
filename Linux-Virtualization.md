# 🖥️ Linux Virtualization Guide

Complete beginner-friendly guide to virtualization on Linux, covering Arch Linux, CachyOS, and other distributions including QEMU/KVM, VirtualBox, Docker, container management, and GPU passthrough.

---

## 📋 Table of Contents

1. [Understanding Virtualization](#understanding-virtualization)
2. [QEMU/KVM Setup](#qemukvm-setup)
3. [virt-manager Configuration](#virt-manager-configuration)
4. [VirtualBox Setup](#virtualbox-setup)
5. [Docker Setup](#docker-setup)
6. [Container Management](#container-management)
7. [GPU Passthrough](#gpu-passthrough)
8. [Performance Optimization](#performance-optimization)
9. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Virtualization

### What is Virtualization?

**Virtualization** allows running multiple operating systems on one computer.

**What it does:**
- **Creates VMs**: Virtual machines (isolated environments)
- **Runs multiple OS**: Different operating systems simultaneously
- **Isolates systems**: VMs are separate from host
- **Resource sharing**: Shares CPU, RAM, disk with host

### Virtualization Types

**Full virtualization:**
- **QEMU/KVM**: Hardware virtualization (Linux native)
- **VMware**: Commercial virtualization
- **VirtualBox**: Cross-platform virtualization

**Container virtualization:**
- **Docker**: Application containers
- **Podman**: Docker alternative
- **LXC**: System containers

### Benefits

**Why use virtualization:**
- **Testing**: Test software safely
- **Isolation**: Isolate applications
- **Multiple OS**: Run different operating systems
- **Development**: Development environments
- **Security**: Isolated environments

---

## ⚡ QEMU/KVM Setup

### Check Hardware Support

**Check CPU virtualization support:**

```bash
# Check CPU features
lscpu | grep -E "vmx|svm"

# Or
grep -E "vmx|svm" /proc/cpuinfo
```

**What this does:**
- Checks CPU virtualization features
- `vmx`: Intel VT-x
- `svm`: AMD-V
- **Need one of these**

### Install QEMU/KVM

**Install packages:**

```bash
# Arch/CachyOS
sudo pacman -S qemu-full virt-manager virt-viewer dnsmasq vde2 bridge-utils openbsd-netcat

# Install libvirt
sudo pacman -S libvirt libvirt-glib

# Enable services
sudo systemctl enable --now libvirtd.service
```

**Debian/Ubuntu:**

```bash
sudo apt install qemu-kvm libvirt-daemon-system virt-manager
```

**Fedora:**

```bash
sudo dnf install @virtualization
```

### Add User to Group

**Add to libvirt group:**

```bash
# Add user to group
sudo usermod -aG libvirt username

# Log out and back in
```

### virt-manager

**GUI for VMs:**

```bash
# Install virt-manager
sudo pacman -S virt-manager

# Launch
virt-manager
```

---

## 🖥️ VirtualBox Setup

### Install VirtualBox

**Install VirtualBox:**

```bash
# Arch/CachyOS
sudo pacman -S virtualbox virtualbox-host-modules-arch

# Debian/Ubuntu
sudo apt install virtualbox

# Fedora
sudo dnf install VirtualBox
```

### Enable VirtualBox

**Load modules:**

```bash
# Load modules
sudo modprobe vboxdrv

# Enable at boot
echo "vboxdrv" | sudo tee -a /etc/modules-load.d/virtualbox.conf
```

---

## 🐳 Docker Setup

### Install Docker

**Install Docker:**

```bash
# Arch/CachyOS
sudo pacman -S docker

# Enable service
sudo systemctl enable docker
sudo systemctl start docker

# Add user to group
sudo usermod -aG docker username
```

**Debian/Ubuntu:**

```bash
sudo apt install docker.io
```

**Fedora:**

```bash
sudo dnf install docker
```

### Docker Compose

**Install Docker Compose:**

```bash
# Arch/CachyOS
sudo pacman -S docker-compose

# Or use plugin
sudo pacman -S docker-compose-plugin
```

---

## 📦 Container Management

### Podman

**Install Podman:**

```bash
# Arch/CachyOS
sudo pacman -S podman

# Debian/Ubuntu
sudo apt install podman

# Fedora
sudo dnf install podman
```

**Podman** is a Docker alternative that doesn't require a daemon.

---

## 🎮 GPU Passthrough

### Prerequisites

**Requirements:**
- **Two GPUs**: One for host, one for VM
- **IOMMU enabled**: In BIOS/UEFI
- **Kernel parameters**: Enable IOMMU

### Enable IOMMU

**Edit GRUB:**

```bash
# Edit GRUB
sudo vim /etc/default/grub
```

**Add kernel parameters:**

```
GRUB_CMDLINE_LINUX_DEFAULT="... intel_iommu=on"
# Or for AMD
GRUB_CMDLINE_LINUX_DEFAULT="... amd_iommu=on"
```

**Regenerate:**

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

**See [Virt-manager Installation Guide](Virt-manager-Arch-Linux)** for detailed GPU passthrough setup.

---

## ⚡ Performance Optimization

### CPU Pinning

**Pin CPU cores:**

```bash
# In virt-manager
# CPU > Topology > Pinning
```

### Memory Allocation

**Allocate memory:**

```bash
# In virt-manager
# Memory > Allocate memory
```

---

## 🔧 Troubleshooting

### VM Not Starting

**Check logs:**

```bash
# Check libvirt logs
journalctl -u libvirtd

# Check VM logs
virsh dumpxml vm-name
```

### Permission Issues

**Check groups:**

```bash
# Check groups
groups

# Should include: libvirt, kvm
```

---

## 📝 Summary

This guide covered virtualization for Arch Linux, CachyOS, and other distributions, including QEMU/KVM, VirtualBox, Docker, and GPU passthrough.

---

## 🔗 Next Steps

- **[Virt-manager Installation Guide](Virt-manager-Arch-Linux)** - Detailed virt-manager setup
- **[Container Orchestration](Linux-Container-Orchestration)** - Container management
- **[Security Configuration](Linux-Security-Configuration)** - Security
- **ArchWiki QEMU**: https://wiki.archlinux.org/title/QEMU
- **ArchWiki KVM**: https://wiki.archlinux.org/title/KVM

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

