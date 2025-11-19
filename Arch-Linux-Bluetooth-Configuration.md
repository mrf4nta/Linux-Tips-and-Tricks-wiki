# 📻 Arch Linux Bluetooth Configuration Guide

Complete beginner-friendly guide to configuring Bluetooth on Arch Linux, including device pairing, audio setup, and troubleshooting.

---

## 📋 Table of Contents

1. [Installing Bluetooth](#installing-bluetooth)
2. [Pairing Devices](#pairing-devices)
3. [Bluetooth Audio](#bluetooth-audio)
4. [Troubleshooting](#troubleshooting)

---

## 🔧 Installing Bluetooth

### Install Bluetooth

**Install packages:**

```bash
# Install Bluetooth
sudo pacman -S bluez bluez-utils

# Enable service
sudo systemctl enable bluetooth
sudo systemctl start bluetooth
```

### GUI Tools

**Install GUI:**

```bash
# Bluetooth manager
sudo pacman -S blueman

# Launch
blueman-manager
```

---

## 🔗 Pairing Devices

### Using bluetoothctl

**Pair device:**

```bash
# Start bluetoothctl
bluetoothctl

# Power on
power on

# Scan
scan on

# Pair
pair MAC-ADDRESS

# Connect
connect MAC-ADDRESS

# Trust
trust MAC-ADDRESS
```

### Using GUI

**Blueman:**

```bash
# Open Blueman
blueman-manager

# Click search
# Select device
# Pair
```

---

## 🎧 Bluetooth Audio

### PulseAudio

**Configure PulseAudio:**

```bash
# Install Bluetooth support
sudo pacman -S pulseaudio-bluetooth

# Restart PulseAudio
pulseaudio -k && pulseaudio --start
```

### PipeWire

**Configure PipeWire:**

```bash
# Install PipeWire Bluetooth
sudo pacman -S pipewire-pulse

# Restart PipeWire
systemctl --user restart pipewire pipewire-pulse
```

---

## 🔧 Troubleshooting

### Device Not Found

**Check adapter:**

```bash
# Check if adapter on
bluetoothctl show

# Power on
bluetoothctl power on
```

### Connection Issues

**Reset:**

```bash
# Restart Bluetooth
sudo systemctl restart bluetooth

# Remove device
bluetoothctl remove MAC-ADDRESS

# Re-pair
```

---

## 📝 Summary

This guide covered Bluetooth installation, pairing, audio setup, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Audio Configuration](Arch-Linux-Audio-Configuration)** - Audio setup
- **[Arch Linux Hardware Configuration](Arch-Linux-Hardware-Configuration)** - More hardware
- **ArchWiki Bluetooth**: https://wiki.archlinux.org/title/Bluetooth

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

