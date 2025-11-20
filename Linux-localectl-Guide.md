# 🌍 Linux localectl Guide

Complete beginner-friendly guide to localectl on Linux, covering Arch Linux, CachyOS, and other distributions including locale configuration, keyboard layout, and system localization.

---

## 📋 Table of Contents

1. [Understanding localectl](#understanding-localectl)
2. [localectl Basics](#localectl-basics)
3. [Locale Configuration](#locale-configuration)
4. [Keyboard Layout](#keyboard-layout)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding localectl

### What is localectl?

**localectl** controls system locale and keyboard (systemd).

**Uses:**
- **View locale**: Show locale settings
- **Set locale**: Configure system locale
- **Keyboard layout**: Set keyboard layout
- **Localization**: Manage system localization

**Why it matters:**
- **Locale management**: Manage system locale
- **Keyboard setup**: Configure keyboard
- **Localization**: System localization

---

## 🌍 localectl Basics

### View Status

**Basic usage:**

```bash
# View locale status
localectl

# Shows locale information
```

### Locale Information

**Complete info:**

```bash
# All locale information
localectl status

# Shows:
# - System locale
# - VC keymap
# - X11 layout
```

---

## 🌐 Locale Configuration

### Set Locale

**Change locale:**

```bash
# Set locale
sudo localectl set-locale LANG=en_US.UTF-8

# Changes system locale
```

### List Locales

**Available locales:**

```bash
# List locales
localectl list-locales

# Shows all available locales
```

---

## ⌨️ Keyboard Layout

### Set Keymap

**Change keyboard:**

```bash
# Set keyboard layout
sudo localectl set-keymap us

# Sets keyboard layout
```

### List Keymaps

**Available keymaps:**

```bash
# List keymaps
localectl list-keymaps

# Shows all available keymaps
```

---

## 🔧 Troubleshooting

### localectl Not Found

**Check systemd:**

```bash
# localectl is part of systemd
# Usually pre-installed on systemd systems

# Check systemd
systemctl --version
```

---

## 📝 Summary

This guide covered localectl usage, locale configuration, and keyboard setup for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Locale and Language](Linux-Locale-and-Language)** - Locale guide
- **[Input Devices](Linux-Input-Devices)** - Input device setup
- **[System Configuration](Linux-System-Configuration)** - System setup
- **localectl Documentation**: `man localectl`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

