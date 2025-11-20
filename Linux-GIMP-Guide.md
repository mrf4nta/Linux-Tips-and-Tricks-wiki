# 🎨 Linux GIMP Guide

Complete beginner-friendly guide to GIMP on Linux, covering Arch Linux, CachyOS, and other distributions including installation, basic usage, and image editing techniques.

---

## 📋 Table of Contents

1. [GIMP Installation](#gimp-installation)
2. [GIMP Basics](#gimp-basics)
3. [Basic Editing](#basic-editing)
4. [Advanced Features](#advanced-features)
5. [Troubleshooting](#troubleshooting)

---

## 📦 GIMP Installation

### Install GIMP

**Arch/CachyOS:**

```bash
# Install GIMP
sudo pacman -S gimp

# With plugins
sudo pacman -S gimp gimp-plugin-registry
```

**Debian/Ubuntu:**

```bash
sudo apt install gimp
```

**Fedora:**

```bash
sudo dnf install gimp
```

### Launch GIMP

**Start GIMP:**

```bash
# Launch GIMP
gimp

# Or from application menu
```

---

## 🎨 GIMP Basics

### Interface

**GIMP interface:**

- **Toolbox**: Left side
- **Image window**: Center
- **Layers/Channels**: Right side
- **Menus**: Top

### Open Image

**Open file:**

1. **File** → **Open**
2. **Select** image file
3. **Click** Open

---

## ✏️ Basic Editing

### Crop Image

**Crop tool:**

1. **Select** Crop tool
2. **Drag** to select area
3. **Press Enter** to crop

### Resize Image

**Resize:**

1. **Image** → **Scale Image**
2. **Set** width/height
3. **Click** Scale

### Adjust Colors

**Color adjustments:**

1. **Colors** → **Levels**
2. **Adjust** sliders
3. **Click** OK

---

## ⚡ Advanced Features

### Layers

**Work with layers:**

1. **Layer** → **New Layer**
2. **Edit** on separate layer
3. **Adjust** opacity/blend mode

### Filters

**Apply filters:**

1. **Filters** menu
2. **Select** filter
3. **Adjust** settings
4. **Apply**

---

## 🔧 Troubleshooting

### GIMP Not Starting

**Check dependencies:**

```bash
# Reinstall GIMP
sudo pacman -S gimp

# Check errors
gimp --verbose
```

### Performance Issues

**Optimize settings:**

1. **Edit** → **Preferences** → **System Resources**
2. **Adjust** memory usage
3. **Enable** tile cache

---

## 📝 Summary

This guide covered GIMP installation, basic usage, and image editing for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Image Editing](Linux-Image-Editing)** - Image editing tools
- **[Multimedia](Linux-Multimedia)** - Media applications
- **GIMP**: https://www.gimp.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

