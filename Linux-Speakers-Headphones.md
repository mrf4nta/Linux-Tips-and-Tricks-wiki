# 🔊 Linux Speakers and Headphones Guide

Complete beginner-friendly guide to speakers and headphones on Linux, covering Arch Linux, CachyOS, and other distributions including audio device setup, configuration, and troubleshooting.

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

### Wrong Device

**Switch device:**

```bash
# List sinks
pactl list sinks short

# Set default
pactl set-default-sink sink-name
```

---

## 📝 Summary

This guide covered speakers and headphones for Arch Linux, CachyOS, and other distributions, including setup, configuration, and troubleshooting.

---

## 🔗 Next Steps

- **[Audio Configuration](Linux-Audio-Configuration)** - Audio setup
- **[Microphone Configuration](Linux-Microphone-Configuration)** - Microphone setup
- **[Bluetooth Configuration](Linux-Bluetooth-Configuration)** - Bluetooth audio
- **ArchWiki Audio**: https://wiki.archlinux.org/title/PulseAudio

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

