# 🖥️ Linux machinectl Guide

Complete beginner-friendly guide to machinectl on Linux, covering Arch Linux, CachyOS, and other distributions including container management, systemd-nspawn containers, and machine control.

---

## 📋 Table of Contents

1. [Understanding machinectl](#understanding-machinectl)
2. [machinectl Basics](#machinectl-basics)
3. [Container Management](#container-management)
4. [Machine Control](#machine-control)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding machinectl

### What is machinectl?

**machinectl** controls systemd-nspawn containers.

**Uses:**
- **List containers**: Show containers
- **Start containers**: Start containers
- **Stop containers**: Stop containers
- **Container management**: Manage containers

**Why it matters:**
- **Container management**: Manage systemd containers
- **Systemd-nspawn**: Control nspawn containers
- **Virtualization**: Lightweight virtualization

---

## 🖥️ machinectl Basics

### List Machines

**Basic usage:**

```bash
# List containers
machinectl list

# Shows all containers
```

### Machine Status

**Container status:**

```bash
# Container status
machinectl status container-name

# Shows container status
```

---

## 🔄 Container Management

### Start Container

**Start machine:**

```bash
# Start container
sudo machinectl start container-name

# Starts container
```

### Stop Container

**Stop machine:**

```bash
# Stop container
sudo machinectl stop container-name

# Stops container
```

---

## 🎮 Machine Control

### Shell Access

**Access container:**

```bash
# Get shell in container
sudo machinectl shell container-name

# Opens shell in container
```

### Container Logs

**View logs:**

```bash
# Container logs
sudo journalctl -M container-name

# Shows container logs
```

---

## 🔧 Troubleshooting

### machinectl Not Found

**Check systemd:**

```bash
# machinectl is part of systemd
# Usually pre-installed on systemd systems

# Check systemd
systemctl --version
```

---

## 📝 Summary

This guide covered machinectl usage, container management, and systemd-nspawn control for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Virtualization](Linux-Virtualization)** - Virtualization guide
- **[systemd-nspawn Guide](Linux-systemd-nspawn-Guide)** - Container creation
- **machinectl Documentation**: `man machinectl`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

