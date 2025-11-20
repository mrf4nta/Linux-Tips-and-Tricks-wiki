# 🐳 Linux Podman Guide

Complete beginner-friendly guide to Podman on Linux, covering Arch Linux, CachyOS, and other distributions including installation, container management, and rootless containers.

---

## 📋 Table of Contents

1. [Podman Installation](#podman-installation)
2. [Podman Basics](#podman-basics)
3. [Rootless Containers](#rootless-containers)
4. [Container Management](#container-management)
5. [Troubleshooting](#troubleshooting)

---

## 📦 Podman Installation

### Install Podman

**Arch/CachyOS:**

```bash
# Install Podman
sudo pacman -S podman podman-compose

# Install rootless support
sudo pacman -S slirp4netns
```

**Debian/Ubuntu:**

```bash
sudo apt install podman
```

**Fedora:**

```bash
sudo dnf install podman
```

### Verify Installation

**Check Podman:**

```bash
# Check version
podman --version

# Test Podman
podman run hello-world
```

---

## 🐳 Podman Basics

### Run Container

**Basic usage:**

```bash
# Run container
podman run nginx

# Run in background
podman run -d nginx

# Run with name
podman run --name my-nginx nginx
```

### Container Management

**Manage containers:**

```bash
# List containers
podman ps
podman ps -a

# Stop container
podman stop container-name

# Start container
podman start container-name

# Remove container
podman rm container-name
```

---

## 👤 Rootless Containers

### Rootless Mode

**Podman advantage:**

```bash
# Run without sudo
podman run nginx

# No root required
# More secure
```

### Configure Rootless

**Setup rootless:**

```bash
# Enable user namespaces
echo "kernel.unprivileged_userns_clone=1" | sudo tee -a /etc/sysctl.conf

# Reboot or apply
sudo sysctl -p
```

---

## 📦 Container Management

### Execute Commands

**Run commands:**

```bash
# Execute command
podman exec -it container-name /bin/bash

# Run command
podman exec container-name command
```

### View Logs

**Container logs:**

```bash
# View logs
podman logs container-name

# Follow logs
podman logs -f container-name
```

---

## 🔧 Troubleshooting

### Podman Not Working

**Check configuration:**

```bash
# Check Podman
podman info

# Check user namespace
cat /proc/sys/kernel/unprivileged_userns_clone
```

### Network Issues

**Fix networking:**

```bash
# Install network support
sudo pacman -S slirp4netns

# Check network
podman network ls
```

---

## 📝 Summary

This guide covered Podman installation, rootless containers, and container management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Docker Guide](Linux-Docker-Guide)** - Docker setup
- **[Virtualization](Linux-Virtualization)** - Virtualization
- **Podman**: https://podman.io/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

