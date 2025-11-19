# 🎬 Arch Linux Multimedia Guide

Complete beginner-friendly guide to multimedia on Arch Linux, including video playback, audio editing, codecs, media servers, and multimedia applications.

---

## 📋 Table of Contents

1. [Codecs Installation](#codecs-installation)
2. [Video Players](#video-players)
3. [Audio Players](#audio-players)
4. [Media Editing](#media-editing)
5. [Media Servers](#media-servers)
6. [Streaming](#streaming)

---

## 🎥 Codecs Installation

### Install Codecs

**Install multimedia codecs:**

```bash
# Install codecs
sudo pacman -S gstreamer gst-plugins-base gst-plugins-good gst-plugins-bad gst-plugins-ugly

# Install additional codecs
sudo pacman -S gst-libav

# For 32-bit support
sudo pacman -S lib32-gst-plugins-base lib32-gst-plugins-good lib32-gst-plugins-bad lib32-gst-plugins-ugly
```

### FFmpeg

**Install FFmpeg:**

```bash
# Install FFmpeg
sudo pacman -S ffmpeg

# Check codecs
ffmpeg -codecs
```

---

## 🎬 Video Players

### VLC

**Install VLC:**

```bash
# Install VLC
sudo pacman -S vlc

# Launch
vlc
```

### MPV

**Install MPV:**

```bash
# Install MPV
sudo pacman -S mpv

# Launch
mpv video.mp4

# With GUI
mpv --player-operation-mode=pseudo-gui video.mp4
```

### MPlayer

**Install MPlayer:**

```bash
# Install MPlayer
sudo pacman -S mplayer

# Launch
mplayer video.mp4
```

---

## 🎵 Audio Players

### Audacious

**Install Audacious:**

```bash
# Install Audacious
sudo pacman -S audacious

# Launch
audacious
```

### Clementine

**Install Clementine:**

```bash
# Install Clementine
sudo pacman -S clementine

# Launch
clementine
```

### Rhythmbox

**Install Rhythmbox:**

```bash
# Install Rhythmbox
sudo pacman -S rhythmbox

# Launch
rhythmbox
```

---

## ✂️ Media Editing

### Video Editing

**Kdenlive:**

```bash
# Install Kdenlive
sudo pacman -S kdenlive

# Launch
kdenlive
```

**OpenShot:**

```bash
# Install OpenShot
yay -S openshot-qt

# Launch
openshot-qt
```

**DaVinci Resolve:**

```bash
# See DaVinci Resolve guide
# Install from Blackmagic website
```

### Audio Editing

**Audacity:**

```bash
# Install Audacity
sudo pacman -S audacity

# Launch
audacity
```

**Ardour:**

```bash
# Install Ardour
sudo pacman -S ardour

# Launch
ardour
```

---

## 🖥️ Media Servers

### Plex

**Install Plex:**

```bash
# Install Plex
yay -S plex-media-server

# Enable service
sudo systemctl enable plexmediaserver
sudo systemctl start plexmediaserver

# Access: http://localhost:32400/web
```

### Jellyfin

**Install Jellyfin:**

```bash
# Install Jellyfin
sudo pacman -S jellyfin

# Enable service
sudo systemctl enable jellyfin
sudo systemctl start jellyfin

# Access: http://localhost:8096
```

### Kodi

**Install Kodi:**

```bash
# Install Kodi
sudo pacman -S kodi

# Launch
kodi
```

---

## 📺 Streaming

### OBS Studio

**Install OBS:**

```bash
# Install OBS
sudo pacman -S obs-studio

# Launch
obs
```

### Streamlabs OBS

**Install Streamlabs:**

```bash
# Install Streamlabs
yay -S streamlabs-obs-bin

# Launch
streamlabs-obs
```

---

## 📝 Summary

This guide covered:

1. **Codecs** - Install multimedia codecs
2. **Video players** - VLC, MPV, MPlayer
3. **Audio players** - Audacious, Clementine
4. **Editing** - Video and audio editing
5. **Media servers** - Plex, Jellyfin, Kodi
6. **Streaming** - OBS Studio

**Key Takeaways:**
- Install codecs for playback
- VLC supports most formats
- MPV is lightweight
- Use media servers for streaming
- OBS for streaming/recording

---

## 🔗 Next Steps

- **[Arch Linux Audio Configuration](Arch-Linux-Audio-Configuration)** - Audio setup
- **[Arch Linux Graphics Drivers](Arch-Linux-Graphics-Drivers)** - GPU setup
- **ArchWiki Multimedia**: https://wiki.archlinux.org/title/List_of_applications/Multimedia

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

