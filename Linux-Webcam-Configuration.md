# 📹 Linux Webcam Configuration Guide

Complete beginner-friendly guide to webcam configuration on Linux, covering Arch Linux, CachyOS, and other distributions including webcam detection, testing, and webcam applications.

---

## 📋 Table of Contents

1. [Webcam Detection](#webcam-detection)
2. [Testing Webcam](#testing-webcam)
3. [Webcam Applications](#webcam-applications)
4. [Troubleshooting](#troubleshooting)

---

## 🔍 Webcam Detection

### Check Webcam

**Detect webcam:**

```bash
# List USB devices
lsusb | grep -i camera

# Check video devices
ls -l /dev/video*

# Check kernel messages
dmesg | grep -i video
```

---

## 🧪 Testing Webcam

### v4l2

**Test with v4l2:**

```bash
# Install v4l-utils
sudo pacman -S v4l-utils

# List devices
v4l2-ctl --list-devices

# Capture image
v4l2-ctl --device=/dev/video0 --stream-mmap --stream-to=test.raw --stream-count=1
```

### ffmpeg

**Test with ffmpeg:**

```bash
# Install FFmpeg
sudo pacman -S ffmpeg

# Capture image
ffmpeg -f v4l2 -i /dev/video0 -frames:v 1 test.jpg

# Record video
ffmpeg -f v4l2 -i /dev/video0 -t 10 output.mp4
```

---

## 📱 Webcam Applications

### Cheese

**Install Cheese:**

```bash
# Arch/CachyOS
sudo pacman -S cheese

# Launch
cheese
```

### guvcview

**Install guvcview:**

```bash
# Arch/CachyOS
sudo pacman -S guvcview

# Launch
guvcview
```

---

## 🔧 Troubleshooting

### Webcam Not Detected

**Check webcam:**

```bash
# Check USB
lsusb | grep -i camera

# Check video devices
ls -l /dev/video*

# Check kernel messages
dmesg | grep -i video
```

### Permission Issues

**Fix permissions:**

```bash
# Add user to video group
sudo usermod -aG video username

# Log out and back in
```

---

## 📝 Summary

This guide covered webcam configuration for Arch Linux, CachyOS, and other distributions, including detection, testing, and applications.

---

## 🔗 Next Steps

- **[Hardware Detection](Linux-Hardware-Detection)** - Hardware setup
- **[Multimedia](Linux-Multimedia)** - Media applications
- **ArchWiki Webcam**: https://wiki.archlinux.org/title/Webcam_setup

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

