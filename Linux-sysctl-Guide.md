# ⚙️ Linux sysctl Guide

Complete beginner-friendly guide to sysctl on Linux, covering Arch Linux, CachyOS, and other distributions including kernel parameters, system tuning, and performance optimization.

---

## 📋 Table of Contents

1. [Understanding sysctl](#understanding-sysctl)
2. [Viewing Parameters](#viewing-parameters)
3. [Setting Parameters](#setting-parameters)
4. [Common Parameters](#common-parameters)
5. [Performance Tuning](#performance-tuning)
6. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding sysctl

### What is sysctl?

**sysctl** configures kernel parameters at runtime.

**Uses:**
- **Network tuning**: Optimize network performance
- **Memory management**: Configure memory settings
- **Security**: Harden system settings
- **Performance**: Optimize system performance

**Why it matters:**
- **Runtime changes**: Modify settings without reboot
- **System optimization**: Tune for your needs
- **Troubleshooting**: Fix system issues

---

## 📊 Viewing Parameters

### List All Parameters

**View parameters:**

```bash
# List all parameters
sysctl -a

# List specific category
sysctl -a | grep net

# View single parameter
sysctl kernel.hostname
```

### Common Categories

**Parameter categories:**

```bash
# Network parameters
sysctl -a | grep net

# Kernel parameters
sysctl -a | grep kernel

# Virtual memory
sysctl -a | grep vm
```

---

## ⚙️ Setting Parameters

### Temporary Changes

**Set temporarily:**

```bash
# Set parameter
sudo sysctl kernel.hostname=myhost

# Set network parameter
sudo sysctl net.ipv4.ip_forward=1
```

**Note:** Changes are lost after reboot.

### Permanent Changes

**Make permanent:**

```bash
# Edit sysctl config
sudo vim /etc/sysctl.conf
```

**Add:**

```
# Network forwarding
net.ipv4.ip_forward = 1

# Kernel hostname
kernel.hostname = myhost
```

**Apply:**

```bash
# Apply changes
sudo sysctl -p
```

---

## 🔧 Common Parameters

### Network Parameters

**Network settings:**

```bash
# Enable IP forwarding
net.ipv4.ip_forward = 1

# Disable ICMP redirects
net.ipv4.conf.all.accept_redirects = 0

# TCP keepalive
net.ipv4.tcp_keepalive_time = 600
```

### Memory Parameters

**Memory settings:**

```bash
# Swappiness (0-100)
vm.swappiness = 10

# Overcommit memory
vm.overcommit_memory = 1
```

### Security Parameters

**Security settings:**

```bash
# Disable IP source routing
net.ipv4.conf.all.accept_source_route = 0

# Enable SYN cookies
net.ipv4.tcp_syncookies = 1
```

---

## ⚡ Performance Tuning

### Network Performance

**Optimize network:**

```bash
# Increase TCP buffer sizes
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216
```

### File System Performance

**Optimize filesystem:**

```bash
# Increase file handles
fs.file-max = 2097152

# Inotify limits
fs.inotify.max_user_watches = 524288
```

---

## 🔧 Troubleshooting

### Parameter Not Applied

**Check configuration:**

```bash
# Verify parameter
sysctl parameter-name

# Check config file
cat /etc/sysctl.conf

# Apply manually
sudo sysctl -p
```

### Invalid Parameter

**Test parameter:**

```bash
# Test before applying
sudo sysctl -w parameter=value

# Check if valid
sysctl parameter-name
```

---

## 📝 Summary

This guide covered sysctl usage, parameter configuration, and system tuning for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Performance Tuning](Linux-Performance-Tuning)** - System optimization
- **[System Configuration](Linux-System-Configuration)** - System setup
- **[Networking](Linux-Networking)** - Network configuration
- **sysctl Documentation**: `man sysctl`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

