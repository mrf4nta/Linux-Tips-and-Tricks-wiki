# 🎥 Linux FFmpeg Guide

Complete beginner-friendly guide to FFmpeg on Linux, covering Arch Linux, CachyOS, and other distributions including installation, video/audio conversion, and encoding.

---

## 📋 Table of Contents

1. [FFmpeg Installation](#ffmpeg-installation)
2. [Basic Usage](#basic-usage)
3. [Video Conversion](#video-conversion)
4. [Audio Conversion](#audio-conversion)
5. [Advanced Operations](#advanced-operations)
6. [Troubleshooting](#troubleshooting)

---

## 📦 FFmpeg Installation

### Install FFmpeg

**Arch/CachyOS:**

```bash
# Install FFmpeg
sudo pacman -S ffmpeg

# With all codecs
sudo pacman -S ffmpeg ffmpeg-full
```

**Debian/Ubuntu:**

```bash
sudo apt install ffmpeg
```

**Fedora:**

```bash
sudo dnf install ffmpeg
```

### Verify Installation

**Check FFmpeg:**

```bash
# Check version
ffmpeg -version

# List codecs
ffmpeg -codecs
```

---

## 🎬 Basic Usage

### Convert Video

**Basic conversion:**

```bash
# Convert video format
ffmpeg -i input.mp4 output.avi

# Convert with quality
ffmpeg -i input.mp4 -crf 23 output.mp4
```

### Extract Audio

**Extract audio from video:**

```bash
# Extract audio
ffmpeg -i video.mp4 -vn -acodec copy audio.aac

# Or convert audio format
ffmpeg -i video.mp4 -vn audio.mp3
```

---

## 🎥 Video Conversion

### Video Formats

**Convert formats:**

```bash
# MP4 to AVI
ffmpeg -i input.mp4 output.avi

# MP4 to MKV
ffmpeg -i input.mp4 output.mkv

# With quality settings
ffmpeg -i input.mp4 -c:v libx264 -crf 23 output.mp4
```

### Resize Video

**Change resolution:**

```bash
# Resize to 1080p
ffmpeg -i input.mp4 -vf scale=1920:1080 output.mp4

# Resize to 720p
ffmpeg -i input.mp4 -vf scale=1280:720 output.mp4
```

---

## 🎵 Audio Conversion

### Audio Formats

**Convert audio:**

```bash
# MP3 to WAV
ffmpeg -i input.mp3 output.wav

# WAV to FLAC
ffmpeg -i input.wav output.flac

# With quality
ffmpeg -i input.mp3 -b:a 320k output.mp3
```

---

## ⚙️ Advanced Operations

### Cut Video

**Trim video:**

```bash
# Cut from 10s to 30s
ffmpeg -i input.mp4 -ss 00:00:10 -t 00:00:20 output.mp4
```

### Merge Videos

**Concatenate videos:**

```bash
# Create file list
echo "file 'video1.mp4'" > list.txt
echo "file 'video2.mp4'" >> list.txt

# Merge
ffmpeg -f concat -safe 0 -i list.txt -c copy output.mp4
```

---

## 🔧 Troubleshooting

### Codec Errors

**Check codecs:**

```bash
# List available codecs
ffmpeg -codecs

# Install codecs if needed
sudo pacman -S ffmpeg-full
```

### Conversion Errors

**Check input:**

```bash
# Get video info
ffmpeg -i input.mp4

# Check format
file input.mp4
```

---

## 📝 Summary

This guide covered FFmpeg installation, basic usage, video/audio conversion, and advanced operations for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Multimedia](Linux-Multimedia)** - Media applications
- **[Video Editing](Linux-Video-Editing-Guide)** - Video editing
- **FFmpeg Documentation**: https://ffmpeg.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

