# 🎮 Linux Steam Guide

Complete beginner-friendly guide to Steam on Linux, covering Arch Linux, CachyOS, and other distributions including installation, configuration, Proton setup, and troubleshooting.

---

## 📋 Table of Contents

1. [Steam Installation](#steam-installation)
2. [Steam Configuration](#steam-configuration)
3. [Proton Setup](#proton-setup)
4. [Steam Runtime](#steam-runtime)
5. [Troubleshooting](#troubleshooting)

---

## 🎮 Steam Installation

### Install Steam

**Arch/CachyOS:**

```bash
# Install Steam
sudo pacman -S steam steam-native-runtime

# For 32-bit support (required)
sudo pacman -S lib32-mesa lib32-nvidia-utils  # NVIDIA
# Or
sudo pacman -S lib32-mesa lib32-vulkan-radeon  # AMD
```

**Debian/Ubuntu:**

```bash
sudo apt install steam-installer
```

**Fedora:**

```bash
sudo dnf install steam
```

### Launch Steam

**Start Steam:**

```bash
# Launch Steam
steam

# Or from application menu
```

---

## ⚙️ Steam Configuration

### First Launch

**Initial setup:**

1. **Login** to your Steam account
2. **Steam Guard** - Enable two-factor authentication
3. **Library** - Your games will appear here

### Steam Settings

**Configure Steam:**

1. **Steam** → **Settings**
2. **Downloads** - Set download region
3. **Steam Play** - Enable Proton
4. **Controller** - Configure gamepads

---

## 🚀 Proton Setup

### Enable Proton

**Enable Steam Play:**

1. **Steam** → **Settings** → **Steam Play**
2. **Enable Steam Play for all titles**
3. **Select Proton version** (latest recommended)

### Install Proton-GE

**Community Proton:**

```bash
# Download from GitHub
# https://github.com/GloriousEggroll/proton-ge-custom

# Place in:
~/.steam/steam/compatibilitytools.d/

# Restart Steam
```

---

## 🔧 Steam Runtime

### Runtime Options

**Two runtimes:**

- **steam**: Uses Steam runtime (default)
- **steam-native-runtime**: Uses system libraries

**Choose based on:**
- **steam**: Better compatibility
- **steam-native-runtime**: Better performance

---

## 🔧 Troubleshooting

### Steam Not Launching

**Check dependencies:**

```bash
# Install missing libraries
sudo pacman -S lib32-gtk2 lib32-libappindicator-gtk2
```

### Games Not Running

**Check Proton:**

```bash
# Enable Proton logging
PROTON_LOG=1 %command%

# Check logs
cat ~/steam-*.log
```

---

## 📝 Summary

This guide covered Steam installation, configuration, Proton setup, and troubleshooting for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Gaming Configuration](Linux-Gaming-Configuration)** - Complete gaming setup
- **[Graphics Drivers](Linux-Graphics-Drivers)** - GPU drivers
- **Steam for Linux**: https://store.steampowered.com/linux

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

