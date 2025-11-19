# 🔊 Arch Linux Speakers and Headphones Guide

Complete beginner-friendly guide to speakers and headphones on Arch Linux, including audio device setup, configuration, and troubleshooting.

---

## 📋 Table of Contents

1. [Audio Device Setup](#audio-device-setup)
2. [Speaker Configuration](#speaker-configuration)
3. [Headphone Configuration](#headphone-configuration)
4. [Troubleshooting](#troubleshooting)

---

## 🎧 Audio Device Setup

### Check Audio Devices

**List devices:**

```bash
# List sinks
pactl list sinks short

# List sources
pactl list sources short

# Check ALSA
aplay -l
```

---

## 🔊 Speaker Configuration

### Set Default Output

**Configure speakers:**

```bash
# List sinks
pactl list sinks short

# Set default sink
pactl set-default-sink sink-name

# Test sound
speaker-test -c 2
```

---

## 🎧 Headphone Configuration

### Headphone Setup

**Configure headphones:**

```bash
# List sinks
pactl list sinks short

# Set default sink
pactl set-default-sink headphone-sink

# Or use GUI
pavucontrol
```

### Auto-Switch

**Auto-switch:**

```bash
# Install auto-switch
yay -S pulseaudio-switcher

# Or configure manually
# Edit PulseAudio config
```

---

## 🔧 Troubleshooting

### No Sound

**Check audio:**

```bash
# Check if muted
pactl list sinks | grep -i mute

# Unmute
pactl set-sink-mute sink-name false

# Increase volume
pactl set-sink-volume sink-name 100%
```

### Device Not Detected

**Check hardware:**

```bash
# Check USB devices
lsusb | grep -i audio

# Check PCI devices
lspci | grep -i audio

# Check kernel messages
dmesg | grep -i audio
```

---

## 📝 Summary

This guide covered audio device setup, speakers, headphones, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Audio Configuration](Arch-Linux-Audio-Configuration)** - Audio setup
- **[Arch Linux Hardware Detection](Arch-Linux-Hardware-Detection)** - Hardware
- **ArchWiki Audio**: https://wiki.archlinux.org/title/PulseAudio

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

