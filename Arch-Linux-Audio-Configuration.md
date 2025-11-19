# 🔊 Arch Linux Audio Configuration Guide

Complete beginner-friendly guide to configuring audio on Arch Linux, including PulseAudio, PipeWire, ALSA, and audio troubleshooting.

---

## 📋 Table of Contents

1. [Understanding Audio Systems](#understanding-audio-systems)
2. [PulseAudio Setup](#pulseaudio-setup)
3. [PipeWire Setup](#pipewire-setup)
4. [ALSA Configuration](#alsa-configuration)
5. [Audio Device Management](#audio-device-management)
6. [Bluetooth Audio](#bluetooth-audio)
7. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Audio Systems

### Audio Stack

**Linux audio layers:**

1. **ALSA**: Low-level audio driver
2. **PulseAudio/PipeWire**: Audio server
3. **Applications**: Use audio server

### Audio Systems

**Available systems:**

- **PulseAudio**: Traditional audio server
- **PipeWire**: Modern replacement
- **ALSA**: Direct hardware access

---

## 🔊 PulseAudio Setup

### Install PulseAudio

**Install PulseAudio:**

```bash
# Install PulseAudio
sudo pacman -S pulseaudio pulseaudio-alsa pavucontrol

# For Bluetooth
sudo pacman -S pulseaudio-bluetooth
```

### Enable PulseAudio

**Start PulseAudio:**

```bash
# Enable user service
systemctl --user enable pulseaudio
systemctl --user start pulseaudio

# Check status
systemctl --user status pulseaudio
```

### PulseAudio Control

**GUI control:**

```bash
# Open PulseAudio Volume Control
pavucontrol

# Or from terminal
pulseaudio -k && pulseaudio --start
```

### Configure PulseAudio

**Edit config:**

```bash
# User config
vim ~/.config/pulse/default.pa

# System config
sudo vim /etc/pulse/default.pa
```

**Common settings:**

```
# Set default sink
set-default-sink alsa_output.pci-0000_00_1f.3.analog-stereo

# Set default source
set-default-source alsa_input.pci-0000_00_1f.3.analog-stereo
```

---

## 🎵 PipeWire Setup

### Install PipeWire

**Install PipeWire:**

```bash
# Install PipeWire
sudo pacman -S pipewire pipewire-pulse pipewire-alsa pipewire-jack

# For Bluetooth
sudo pacman -S pipewire-pulse pipewire-alsa
```

### Enable PipeWire

**Start PipeWire:**

```bash
# Enable services
systemctl --user enable pipewire pipewire-pulse pipewire-media-session

# Start services
systemctl --user start pipewire pipewire-pulse pipewire-media-session

# Check status
systemctl --user status pipewire
```

### PipeWire Control

**GUI control:**

```bash
# Install control tools
sudo pacman -S wireplumber helvum

# Open control
helvum
```

### Migrate from PulseAudio

**Switch to PipeWire:**

```bash
# Stop PulseAudio
systemctl --user stop pulseaudio
systemctl --user disable pulseaudio

# Start PipeWire
systemctl --user enable pipewire pipewire-pulse
systemctl --user start pipewire pipewire-pulse
```

---

## 🎤 ALSA Configuration

### ALSA Basics

**ALSA (Advanced Linux Sound Architecture):**

```bash
# Install ALSA
sudo pacman -S alsa-utils alsa-firmware

# Test sound
speaker-test -c 2

# List devices
aplay -l
```

### ALSA Mixer

**Control volume:**

```bash
# Open ALSA mixer
alsamixer

# Or use amixer
amixer set Master 50%
```

### ALSA Configuration

**Edit ALSA config:**

```bash
# User config
vim ~/.asoundrc

# System config
sudo vim /etc/asound.conf
```

**Example config:**

```
pcm.!default {
    type hw
    card 0
}

ctl.!default {
    type hw
    card 0
}
```

---

## 🎧 Audio Device Management

### List Audio Devices

**Check available devices:**

```bash
# List PulseAudio sinks
pactl list short sinks

# List PulseAudio sources
pactl list short sources

# List ALSA devices
aplay -l
arecord -l
```

### Set Default Device

**Configure default:**

```bash
# Set default sink (PulseAudio)
pactl set-default-sink sink-name

# Set default source
pactl set-default-source source-name
```

### Switch Audio Device

**Change device:**

```bash
# List sinks
pactl list sinks short

# Set default
pactl set-default-sink 1

# Move application
pactl move-sink-input input-index sink-name
```

---

## 📻 Bluetooth Audio

### Install Bluetooth

**Setup Bluetooth:**

```bash
# Install Bluetooth
sudo pacman -S bluez bluez-utils

# Enable service
sudo systemctl enable bluetooth
sudo systemctl start bluetooth
```

### Connect Bluetooth Audio

**Pair device:**

```bash
# Start Bluetooth
bluetoothctl

# Scan for devices
scan on

# Pair device
pair MAC-ADDRESS

# Connect
connect MAC-ADDRESS

# Trust device
trust MAC-ADDRESS
```

### PulseAudio Bluetooth

**Enable Bluetooth support:**

```bash
# Install Bluetooth module
sudo pacman -S pulseaudio-bluetooth

# Restart PulseAudio
pulseaudio -k && pulseaudio --start
```

### PipeWire Bluetooth

**Bluetooth with PipeWire:**

```bash
# Install support
sudo pacman -S pipewire-pulse

# Restart PipeWire
systemctl --user restart pipewire pipewire-pulse
```

---

## 🔧 Troubleshooting

### No Sound

**Check audio system:**

```bash
# Check if PulseAudio running
pulseaudio --check -v

# Restart PulseAudio
pulseaudio -k && pulseaudio --start

# Check ALSA
alsamixer
```

### Audio Device Not Detected

**Check hardware:**

```bash
# List PCI audio devices
lspci | grep Audio

# Check kernel modules
lsmod | grep snd

# Load module
sudo modprobe snd-hda-intel
```

### Volume Too Low

**Increase volume:**

```bash
# ALSA mixer
alsamixer

# Or use amixer
amixer set Master 100%
amixer set PCM 100%
```

### Audio Cracking/Popping

**Fix audio issues:**

```bash
# Edit PulseAudio config
vim ~/.config/pulse/daemon.conf
```

**Add:**
```
default-sample-rate = 48000
avoid-resampling = yes
```

**Restart:**
```bash
pulseaudio -k && pulseaudio --start
```

### Microphone Not Working

**Check microphone:**

```bash
# List sources
pactl list sources short

# Set default source
pactl set-default-source source-name

# Test recording
arecord -d 5 test.wav
aplay test.wav
```

---

## 📝 Summary

This guide covered:

1. **Audio systems** - ALSA, PulseAudio, PipeWire
2. **PulseAudio** - Traditional audio server
3. **PipeWire** - Modern audio system
4. **ALSA** - Low-level audio
5. **Device management** - Switch devices
6. **Bluetooth audio** - Wireless audio
7. **Troubleshooting** - Common issues

**Key Takeaways:**
- PulseAudio is traditional choice
- PipeWire is modern replacement
- ALSA is low-level driver
- Use `pavucontrol` for GUI control
- Check `alsamixer` for hardware control

---

## 🔗 Next Steps

- **[Arch Linux Graphics Drivers](Arch-Linux-Graphics-Drivers)** - GPU setup
- **[Arch Linux Hardware Configuration](Arch-Linux-Hardware-Configuration)** - More hardware
- **ArchWiki PulseAudio**: https://wiki.archlinux.org/title/PulseAudio
- **ArchWiki PipeWire**: https://wiki.archlinux.org/title/PipeWire

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

