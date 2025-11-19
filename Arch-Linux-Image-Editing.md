# 🎨 Arch Linux Image Editing Guide

Complete beginner-friendly guide to image editing on Arch Linux, including GIMP, Inkscape, Krita, and image manipulation tools.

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
# Install GIMP
sudo pacman -S gimp

# Launch
gimp
```

### Krita

**Install Krita:**

```bash
# Install Krita
sudo pacman -S krita

# Launch
krita
```

### Pinta

**Install Pinta:**

```bash
# Install Pinta
sudo pacman -S pinta

# Launch
pinta
```

---

## ✏️ Vector Image Editors

### Inkscape

**Install Inkscape:**

```bash
# Install Inkscape
sudo pacman -S inkscape

# Launch
inkscape
```

### LibreOffice Draw

**Install Draw:**

```bash
# Install LibreOffice
sudo pacman -S libreoffice-fresh

# Launch Draw
libreoffice --draw
```

---

## 👁️ Image Viewers

### ImageMagick

**Install ImageMagick:**

```bash
# Install ImageMagick
sudo pacman -S imagemagick

# View image
display image.jpg

# Convert
convert image.jpg image.png
```

### feh

**Install feh:**

```bash
# Install feh
sudo pacman -S feh

# View image
feh image.jpg

# Slideshow
feh -D 2 *.jpg
```

---

## 🔄 Image Conversion

### Convert Images

**Using ImageMagick:**

```bash
# Convert format
convert image.jpg image.png

# Resize
convert image.jpg -resize 50% resized.jpg

# Rotate
convert image.jpg -rotate 90 rotated.jpg
```

### Using FFmpeg

**Convert with FFmpeg:**

```bash
# Install FFmpeg
sudo pacman -S ffmpeg

# Convert
ffmpeg -i input.jpg output.png
```

---

## 🔧 Troubleshooting

### Image Not Opening

**Check format:**

```bash
# Check file type
file image.jpg

# Install codecs
sudo pacman -S imagemagick
```

---

## 📝 Summary

This guide covered raster/vector editors, image viewers, conversion, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Multimedia](Arch-Linux-Multimedia)** - Multimedia
- **[Arch Linux Office Software](Arch-Linux-Office-Software)** - Office
- **ArchWiki Image Editing**: https://wiki.archlinux.org/title/List_of_applications/Multimedia#Image_editing

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

