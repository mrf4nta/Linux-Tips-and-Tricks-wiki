# 🎨 Linux Image Editing Guide

Complete beginner-friendly guide to image editing on Linux, covering Arch Linux, CachyOS, and other distributions including GIMP, Inkscape, Krita, and image manipulation tools.

---

## 📋 Table of Contents

1. [Raster Image Editors](#raster-image-editors)
2. [Vector Image Editors](#vector-image-editors)
3. [Image Viewers](#image-viewers)
4. [Image Conversion](#image-conversion)
5. [Troubleshooting](#troubleshooting)

---

## 🖼️ Raster Image Editors

### GIMP

**Install GIMP:**

```bash
# Arch/CachyOS
sudo pacman -S gimp

# Launch
gimp
```

**Debian/Ubuntu:**

```bash
sudo apt install gimp
```

**Fedora:**

```bash
sudo dnf install gimp
```

### Krita

**Install Krita:**

```bash
# Arch/CachyOS
sudo pacman -S krita

# Launch
krita
```

### Pinta

**Install Pinta:**

```bash
# Arch/CachyOS
sudo pacman -S pinta

# Launch
pinta
```

---

## ✏️ Vector Image Editors

### Inkscape

**Install Inkscape:**

```bash
# Arch/CachyOS
sudo pacman -S inkscape

# Launch
inkscape
```

### LibreOffice Draw

**Install Draw:**

```bash
# Arch/CachyOS
sudo pacman -S libreoffice-fresh

# Launch Draw
libreoffice --draw
```

---

## 🖼️ Image Viewers

### Image Viewers

**Install viewers:**

```bash
# feh
sudo pacman -S feh

# sxiv
sudo pacman -S sxiv

# ristretto (XFCE)
sudo pacman -S ristretto
```

---

## 🔄 Image Conversion

### ImageMagick

**Install ImageMagick:**

```bash
# Arch/CachyOS
sudo pacman -S imagemagick

# Convert image
convert input.jpg output.png
```

---

## 🔧 Troubleshooting

### Image Editor Not Working

**Check installation:**

```bash
# Check packages
pacman -Q | grep gimp

# Reinstall
sudo pacman -S gimp
```

---

## 📝 Summary

This guide covered image editing for Arch Linux, CachyOS, and other distributions, including raster, vector editors, and image tools.

---

## 🔗 Next Steps

- **[Multimedia](Linux-Multimedia)** - Media applications
- **[Office Software](Linux-Office-Software)** - Office tools
- **ArchWiki Image Editing**: https://wiki.archlinux.org/title/List_of_applications/Multimedia#Image_editors

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

