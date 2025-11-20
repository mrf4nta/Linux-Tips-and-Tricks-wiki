# 💾 Linux efivar Guide

Complete beginner-friendly guide to efivar on Linux, covering Arch Linux, CachyOS, and other distributions including EFI variable management, UEFI variable access, and firmware variable control.

---

## 📋 Table of Contents

1. [efivar Installation](#efivar-installation)
2. [efivar Basics](#efivar-basics)
3. [Reading Variables](#reading-variables)
4. [Writing Variables](#writing-variables)
5. [Troubleshooting](#troubleshooting)

---

## 📦 efivar Installation

### Install efivar

**Arch/CachyOS:**

```bash
# Install efivar
sudo pacman -S efivar
```

**Debian/Ubuntu:**

```bash
sudo apt install efivar
```

**Fedora:**

```bash
sudo dnf install efivar
```

---

## 💾 efivar Basics

### List Variables

**Basic usage:**

```bash
# List EFI variables
efivar -l

# Shows all EFI variables
```

### Read Variable

**Read value:**

```bash
# Read variable
efivar -n 8be4df61-93ca-11d2-aa0d-00e098032b8c-BootOrder

# -n = name (variable name)
```

---

## 📖 Reading Variables

### Variable Information

**Get info:**

```bash
# Variable information
efivar -p -n VariableName

# -p = print (shows variable)
```

### GUID Format

**Variable format:**

```bash
# Variables use GUID format
# Format: GUID-VariableName
efivar -n GUID-VariableName
```

---

## ✏️ Writing Variables

### Set Variable

**Write variable:**

```bash
# Write variable (advanced, use with caution)
sudo efivar -w -n GUID-VariableName -t type -a attributes -d data

# -w = write
# -t = type
# -a = attributes
# -d = data
```

---

## 🔧 Troubleshooting

### efivar Not Found

**Check installation:**

```bash
# Check efivar
which efivar

# Install if missing
sudo pacman -S efivar
```

---

## 📝 Summary

This guide covered efivar usage, EFI variable management, and UEFI variable access for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[UEFI and Secure Boot](Arch-Linux-UEFI-Secure-Boot)** - UEFI guide
- **[efibootmgr Guide](Linux-efibootmgr-Guide)** - Boot entry management
- **efivar Documentation**: `man efivar`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

