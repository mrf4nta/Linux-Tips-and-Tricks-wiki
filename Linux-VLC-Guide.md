# 📺 Linux VLC Guide

Complete beginner-friendly guide to VLC Media Player on Linux, covering Arch Linux, CachyOS, and other distributions including installation, configuration, and advanced features.

---

## 📋 Table of Contents

1. [VLC Installation](#vlc-installation)
2. [VLC Configuration](#vlc-configuration)
3. [Playback Features](#playback-features)
4. [Streaming](#streaming)
5. [Troubleshooting](#troubleshooting)

---

## 📦 VLC Installation

### Install VLC

**Arch/CachyOS:**

```bash
# Install VLC
sudo pacman -S vlc

# With all codecs
sudo pacman -S vlc vlc-plugin
```

**Debian/Ubuntu:**

```bash
sudo apt install vlc
```

**Fedora:**

```bash
sudo dnf install vlc
```

### Launch VLC

**Start VLC:**

```bash
# Launch VLC
vlc

# Or from application menu
```

---

## ⚙️ VLC Configuration

### VLC Settings

**Configure VLC:**

1. **Tools** → **Preferences**
2. **Video** → Output: Automatic
3. **Audio** → Output: Automatic
4. **Input/Codecs** → Hardware decoding

### Hardware Acceleration

**Enable GPU acceleration:**

1. **Tools** → **Preferences** → **Input/Codecs**
2. **Hardware-accelerated decoding**: Automatic
3. **Video codec**: H.264, H.265

---

## 🎬 Playback Features

### Playback Controls

**VLC controls:**

- **Space**: Play/Pause
- **F**: Fullscreen
- **M**: Mute
- **Arrow keys**: Seek

### Subtitles

**Load subtitles:**

1. **Subtitle** → **Add Subtitle File**
2. **Select** .srt or .vtt file
3. **Adjust** timing if needed

---

## 📡 Streaming

### Stream Media

**Stream to network:**

1. **Media** → **Stream**
2. **Add** source file
3. **Stream** → **Next**
4. **Destination**: HTTP or RTP
5. **Configure** settings

---

## 🔧 Troubleshooting

### Playback Issues

**Check codecs:**

```bash
# Install codecs
sudo pacman -S gstreamer gst-plugins-good gst-plugins-bad gst-plugins-ugly
```

### Audio Not Working

**Check audio:**

```bash
# Restart PulseAudio
pulseaudio -k
pulseaudio --start
```

---

## 📝 Summary

This guide covered VLC installation, configuration, and usage for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Multimedia](Linux-Multimedia)** - Media applications
- **[Hardware Acceleration](Linux-Hardware-Acceleration)** - GPU acceleration
- **VLC**: https://www.videolan.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

