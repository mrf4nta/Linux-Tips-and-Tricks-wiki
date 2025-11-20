# 🎬 Linux Blender Guide

Complete beginner-friendly guide to Blender on Linux, covering Arch Linux, CachyOS, and other distributions including installation, 3D modeling, animation, and video editing.

---

## 📋 Table of Contents

1. [Blender Installation](#blender-installation)
2. [Blender Basics](#blender-basics)
3. [3D Modeling](#3d-modeling)
4. [Animation](#animation)
5. [Rendering](#rendering)
6. [Troubleshooting](#troubleshooting)

---

## 📦 Blender Installation

### Install Blender

**Arch/CachyOS:**

```bash
# Install Blender
sudo pacman -S blender

# With Python support
sudo pacman -S blender python
```

**Debian/Ubuntu:**

```bash
sudo apt install blender
```

**Fedora:**

```bash
sudo dnf install blender
```

### Launch Blender

**Start Blender:**

```bash
# Launch Blender
blender

# Or from application menu
```

---

## 🎨 Blender Basics

### Interface

**Blender interface:**

- **3D Viewport**: Main workspace
- **Outliner**: Scene hierarchy
- **Properties**: Object properties
- **Timeline**: Animation timeline

### Navigation

**Viewport navigation:**

- **Middle mouse**: Rotate view
- **Scroll**: Zoom
- **Shift + Middle mouse**: Pan
- **NumPad 1/3/7**: Front/Side/Top view

---

## 🎭 3D Modeling

### Basic Objects

**Add objects:**

1. **Shift + A** → **Mesh**
2. **Select** object type
3. **Edit** in Edit Mode (Tab)

### Edit Mode

**Edit mesh:**

1. **Tab** to enter Edit Mode
2. **Select** vertices/edges/faces
3. **Transform** with G/R/S keys

---

## 🎬 Animation

### Keyframes

**Animate objects:**

1. **Select** object
2. **I** key → **Insert Keyframe**
3. **Move** timeline
4. **Transform** object
5. **Insert** keyframe again

### Timeline

**Control animation:**

- **Space**: Play/Pause
- **Left/Right arrows**: Frame by frame
- **Timeline**: Scrub through animation

---

## 🎥 Rendering

### Render Settings

**Configure render:**

1. **Properties** → **Render Properties**
2. **Engine**: Cycles or Eevee
3. **Resolution**: Set output size
4. **Render** → **Render Image**

### GPU Rendering

**Enable GPU:**

1. **Edit** → **Preferences** → **System**
2. **Cycles Render Devices**: GPU
3. **Select** your GPU

---

## 🔧 Troubleshooting

### Blender Not Starting

**Check dependencies:**

```bash
# Reinstall Blender
sudo pacman -S blender

# Check errors
blender --verbose
```

### Rendering Issues

**Check GPU:**

```bash
# Check GPU
nvidia-smi  # NVIDIA
# Or
glxinfo | grep "OpenGL renderer"  # AMD/Intel
```

---

## 📝 Summary

This guide covered Blender installation, 3D modeling, animation, and rendering for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Video Editing](Linux-Video-Editing-Guide)** - Video editing
- **[Hardware Acceleration](Linux-Hardware-Acceleration)** - GPU acceleration
- **Blender**: https://www.blender.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

