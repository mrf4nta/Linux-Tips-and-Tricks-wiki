# 🎵 Linux Spotify Guide

Complete beginner-friendly guide to Spotify on Linux, covering Arch Linux, CachyOS, and other distributions including installation, configuration, and troubleshooting.

---

## 📋 Table of Contents

1. [Spotify Installation](#spotify-installation)
2. [Spotify Configuration](#spotify-configuration)
3. [Audio Quality](#audio-quality)
4. [Troubleshooting](#troubleshooting)

---

## 📦 Spotify Installation

### Install Spotify

**Arch/CachyOS:**

```bash
# Install Spotify
sudo pacman -S spotify

# Or from AUR (latest)
yay -S spotify
```

**Debian/Ubuntu:**

```bash
# Add repository
curl -sS https://download.spotify.com/debian/pubkey_5E3C45D7B312C643.gpg | sudo apt-key add -
echo "deb http://repository.spotify.com stable non-free" | sudo tee /etc/apt/sources.list.d/spotify.list
sudo apt update
sudo apt install spotify-client
```

**Fedora:**

```bash
# Install from RPM Fusion
sudo dnf install spotify-client
```

### Launch Spotify

**Start Spotify:**

```bash
# Launch Spotify
spotify

# Or from application menu
```

---

## ⚙️ Spotify Configuration

### Account Setup

**First launch:**

1. **Login** or **Sign up**
2. **Choose** plan (Free or Premium)
3. **Start** listening

### Spotify Settings

**Configure Spotify:**

1. **Settings** (gear icon)
2. **Audio Quality**: Set quality
3. **Playback**: Configure playback
4. **Social**: Social features

---

## 🎧 Audio Quality

### Quality Settings

**Configure quality:**

1. **Settings** → **Audio Quality**
2. **Very High**: 320 kbps (Premium)
3. **High**: 160 kbps
4. **Normal**: 96 kbps
5. **Low**: 24 kbps

### Audio Backend

**Use different backend:**

```bash
# Launch with different backend
spotify --audio-backend=pulseaudio
```

---

## 🔧 Troubleshooting

### Audio Not Working

**Check audio:**

```bash
# Restart PulseAudio
pulseaudio -k
pulseaudio --start

# Check Spotify process
ps aux | grep spotify
```

### Crashes

**Clear cache:**

```bash
# Remove cache
rm -rf ~/.cache/spotify

# Restart Spotify
```

---

## 📝 Summary

This guide covered Spotify installation, configuration, and troubleshooting for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Audio Configuration](Linux-Audio-Configuration)** - Audio setup
- **[Multimedia](Linux-Multimedia)** - Media applications
- **Spotify**: https://www.spotify.com/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

