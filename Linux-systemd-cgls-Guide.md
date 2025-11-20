# 🌳 Linux systemd-cgls Guide

Complete beginner-friendly guide to systemd-cgls on Linux, covering Arch Linux, CachyOS, and other distributions including control group listing, cgroup hierarchy, and system organization.

---

## 📋 Table of Contents

1. [Understanding systemd-cgls](#understanding-systemd-cgls)
2. [systemd-cgls Basics](#systemd-cgls-basics)
3. [Control Group Hierarchy](#control-group-hierarchy)
4. [Cgroup Information](#cgroup-information)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding systemd-cgls

### What is systemd-cgls?

**systemd-cgls** lists control groups.

**Uses:**
- **List cgroups**: Show control groups
- **Hierarchy**: View cgroup hierarchy
- **System organization**: See system organization
- **Cgroup structure**: View cgroup structure

**Why it matters:**
- **System understanding**: Understand system structure
- **Cgroup management**: Manage control groups
- **System organization**: See system organization

---

## 🌳 systemd-cgls Basics

### List All Cgroups

**Basic usage:**

```bash
# List all control groups
systemd-cgls

# Shows cgroup tree
```

### Specific Path

**Path cgroups:**

```bash
# Specific path
systemd-cgls /system.slice

# Shows cgroups under path
```

---

## 📊 Control Group Hierarchy

### Tree Format

**Hierarchical view:**

```bash
# Tree format
systemd-cgls

# Shows cgroup hierarchy
```

### All Slices

**All slices:**

```bash
# All system slices
systemd-cgls

# Shows:
# - system.slice
# - user.slice
# - machine.slice
```

---

## 🔍 Cgroup Information

### With PIDs

**Show processes:**

```bash
# Show process IDs
systemd-cgls --all

# Shows PIDs in cgroups
```

### Machine Format

**Machine-readable:**

```bash
# Machine format
systemd-cgls --machine

# JSON output
```

---

## 🔧 Troubleshooting

### systemd-cgls Not Found

**Check systemd:**

```bash
# systemd-cgls is part of systemd
# Usually pre-installed on systemd systems

# Check systemd
systemctl --version
```

---

## 📝 Summary

This guide covered systemd-cgls usage, control group listing, and system organization for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[systemd-cgtop Guide](Linux-systemd-cgtop-Guide)** - Monitor cgroups
- **[System Configuration](Linux-System-Configuration)** - System setup
- **systemd-cgls Documentation**: `man systemd-cgls`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

