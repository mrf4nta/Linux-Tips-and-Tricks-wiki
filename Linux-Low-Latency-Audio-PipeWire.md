# 🎵 Linux Low-Latency Audio with PipeWire Guide

Complete beginner-friendly guide to achieving low-latency audio in Linux using PipeWire, including configuration, real-time scheduling, buffer tuning, and system optimization for professional audio workloads.

---

## 📋 Table of Contents

1. [Understanding Low-Latency Audio](#understanding-low-latency-audio)
2. [Installing PipeWire](#installing-pipewire)
3. [Enabling Real-Time Scheduling](#enabling-real-time-scheduling)
4. [Configuring PipeWire for Low Latency](#configuring-pipewire-for-low-latency)
5. [Using JACK-Compatible Settings](#using-jack-compatible-settings)
6. [System Optimization](#system-optimization)
7. [Testing Latency](#testing-latency)
8. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Low-Latency Audio

### What is Low-Latency Audio?

**Low-latency audio** means minimal delay between when you play a sound and when you hear it.

**Why it matters:**
- **Music production**: Real-time recording and monitoring
- **Live performance**: No noticeable delay
- **Gaming**: Responsive audio feedback
- **Video editing**: Synchronized audio and video

### What is Latency?

**Latency** is the delay between:
- Input (microphone, MIDI keyboard)
- Processing (effects, mixing)
- Output (speakers, headphones)

**Typical latency:**
- **High latency**: 50-100ms+ (noticeable delay)
- **Medium latency**: 10-50ms (acceptable for most uses)
- **Low latency**: 1-10ms (professional audio)
- **Ultra-low latency**: <1ms (real-time kernels)

### Why Use PipeWire?

**PipeWire** is a modern audio server that:
- Replaces PulseAudio and JACK
- Provides low-latency audio
- Supports professional audio applications
- Works with both consumer and pro audio apps

**Benefits:**
- Lower latency than PulseAudio
- Better than JACK for general use
- Unified audio system
- Modern architecture

---

## 📦 Installing PipeWire

### Check Current Audio System

**Check what's running:**
```bash
# Check if PipeWire is running
systemctl --user status pipewire pipewire-pulse

# Check if PulseAudio is running
systemctl --user status pulseaudio

# Check audio server
pactl info | grep "Server Name"
```

### Install PipeWire (Arch Linux / CachyOS)

**Install PipeWire:**
```bash
# Install PipeWire and dependencies
sudo pacman -S pipewire pipewire-pulse pipewire-jack pipewire-alsa pipewire-audio

# Install additional tools
sudo pacman -S wireplumber helvum pavucontrol
```

**What each package does:**
- `pipewire`: Core PipeWire server
- `pipewire-pulse`: PulseAudio compatibility
- `pipewire-jack`: JACK compatibility
- `pipewire-alsa`: ALSA compatibility
- `wireplumber`: Session manager
- `helvum`: PipeWire graph editor
- `pavucontrol`: Audio control panel

### Install PipeWire (Ubuntu / Debian)

**Install PipeWire:**
```bash
# Install PipeWire
sudo apt install pipewire pipewire-audio-client-libraries pipewire-pulse pipewire-jack

# Install additional tools
sudo apt install wireplumber helvum pavucontrol
```

### Install PipeWire (Fedora)

**Install PipeWire:**
```bash
# Install PipeWire
sudo dnf install pipewire pipewire-pulseaudio pipewire-jack-audio-connection-kit

# Install additional tools
sudo dnf install wireplumber helvum pavucontrol
```

### Enable PipeWire

**Enable PipeWire services:**
```bash
# Enable PipeWire
systemctl --user enable --now pipewire pipewire-pulse wireplumber

# Disable PulseAudio (if installed)
systemctl --user disable --now pulseaudio pulseaudio.socket
```

**Restart session:**
- Log out and log back in
- Or restart your desktop environment

---

## ⚡ Enabling Real-Time Scheduling

### What is Real-Time Scheduling?

**Real-time scheduling** gives audio threads priority over other processes.

**Why it matters:**
- Prevents audio dropouts
- Reduces latency
- Ensures consistent performance

### Add User to Audio Group

**Add user to audio group:**
```bash
# Add current user to audio group
sudo usermod -aG audio $USER

# Verify membership
groups
```

**After adding:**
- Log out and log back in
- Or restart your session

### Configure Real-Time Limits

**Edit limits configuration:**
```bash
# Create audio limits file
sudo vim /etc/security/limits.d/99-audio.conf
```

**Add configuration:**
```
@audio   -  rtprio     95
@audio   -  memlock    unlimited
```

**What this does:**
- `@audio`: Applies to audio group members
- `rtprio 95`: Real-time priority (0-99, higher = more priority)
- `memlock unlimited`: Allows locking memory (prevents swapping)

**Alternative: User-specific limits:**
```
username   -  rtprio     95
username   -  memlock    unlimited
```

**Apply changes:**
- Log out and log back in
- Or restart your session

### Verify Real-Time Priority

**Check if real-time works:**
```bash
# Check limits
ulimit -r

# Should show 95 (or your configured value)
# If it shows -1, real-time is not enabled
```

---

## 🎛️ Configuring PipeWire for Low Latency

### Understanding Buffer Settings

**Key settings:**
- **Sample rate**: How many samples per second (Hz)
- **Quantum**: Frames per period (buffer size)
- **Periods**: Number of buffers

**Lower values = lower latency but higher CPU usage**

### Find Configuration Files

**Locate config files:**
```bash
# System-wide config
ls /usr/share/pipewire/

# User config (create if needed)
mkdir -p ~/.config/pipewire/pipewire.conf.d
```

**Config file locations:**
- System: `/usr/share/pipewire/pipewire.conf`
- User: `~/.config/pipewire/pipewire.conf`
- Client: `~/.config/pipewire/pipewire-client.conf`

### Create Low-Latency Configuration

**Create user config:**
```bash
# Create config directory
mkdir -p ~/.config/pipewire/pipewire.conf.d

# Create low-latency config
vim ~/.config/pipewire/pipewire.conf.d/99-lowlatency.conf
```

**Add configuration:**
```ini
context.properties = {
    # Default sample rate
    default.clock.rate        = 48000
    
    # Quantum (buffer size in frames)
    # Lower = lower latency, higher CPU usage
    # 64 = very low latency (requires powerful CPU)
    # 128 = low latency (recommended for most)
    # 256 = medium latency (more stable)
    default.clock.quantum     = 128
    
    # Min/max quantum range
    default.clock.min-quantum = 32
    default.clock.max-quantum = 2048
    
    # Adjust if you get dropouts
    default.clock.quantum-limit = 8192
}

context.spa-libs = {
    audio.convert.* = audioconvert/libspa-audioconvert
    support.*       = support/libspa-support
}

context.modules = [
    { name = libpipewire-module-rtkit
        args = {
            nice.level   = -11
            rt.prio      = 88
            rt.time.soft = 2000000
            rt.time.hard = 2000000
        }
        flags = [ ifexists nofail ]
    }
]
```

**What each setting does:**
- `default.clock.rate = 48000`: 48kHz sample rate (standard)
- `default.clock.quantum = 128`: 128 frames per period (~2.67ms at 48kHz)
- `default.clock.min-quantum = 32`: Minimum buffer size
- `default.clock.max-quantum = 2048`: Maximum buffer size
- `nice.level = -11`: Higher priority for audio
- `rt.prio = 88`: Real-time priority

### Client Configuration

**Create client config:**
```bash
# Create client config
vim ~/.config/pipewire/client.conf
```

**Add configuration:**
```ini
context.properties = {
    default.clock.rate        = 48000
    default.clock.quantum     = 128
    default.clock.min-quantum = 32
    default.clock.max-quantum = 2048
}
```

### Apply Configuration

**Restart PipeWire:**
```bash
# Restart PipeWire services
systemctl --user restart pipewire pipewire-pulse wireplumber

# Or restart session
# Log out and log back in
```

**Verify settings:**
```bash
# Check PipeWire info
pw-metadata | grep clock

# Check sample rate
pactl info | grep "Default Sample Rate"
```

---

## 🎹 Using JACK-Compatible Settings

### What is JACK?

**JACK** (JACK Audio Connection Kit) is a professional audio server.

**PipeWire can emulate JACK:**
- Applications think they're using JACK
- PipeWire handles the audio
- Better integration than PulseAudio

### Launch JACK Applications

**Use pw-jack wrapper:**
```bash
# Launch application with JACK backend
pw-jack application-name

# Example: Launch QJackCtl
pw-jack qjackctl

# Example: Launch Ardour
pw-jack ardour5
```

### Configure JACK Settings

**Edit JACK config:**
```bash
# Create JACK config
vim ~/.config/jack/conf.xml
```

**Add configuration:**
```xml
<?xml version="1.0"?>
<jack>
    <driver>pipewire</driver>
    <sample-rate>48000</sample-rate>
    <period-size>128</period-size>
    <periods>2</periods>
</jack>
```

**What each setting does:**
- `driver = pipewire`: Use PipeWire backend
- `sample-rate = 48000`: 48kHz sample rate
- `period-size = 128`: 128 frames per period
- `periods = 2`: 2 periods (double buffering)

### Use JACK-Compatible Applications

**Applications that work with PipeWire JACK:**
- Ardour (DAW)
- Reaper (DAW)
- Audacity (with JACK backend)
- QJackCtl (JACK control)
- Carla (plugin host)

---

## 🚀 System Optimization

### CPU Frequency Scaling

**Set CPU to performance mode:**
```bash
# Check current governor
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Set to performance (temporary)
sudo cpupower frequency-set -g performance

# Or use systemd
sudo systemctl enable --now cpupower
```

**Make permanent:**
```bash
# Install cpupower
sudo pacman -S cpupower  # Arch/CachyOS
sudo apt install linux-cpupower  # Ubuntu/Debian
sudo dnf install kernel-tools  # Fedora

# Enable service
sudo systemctl enable --now cpupower.service

# Edit config
sudo vim /etc/default/cpupower  # Ubuntu/Debian
# Add: GOVERNOR="performance"
```

### Use Low-Latency Kernel

**Install low-latency kernel (Arch Linux / CachyOS):**
```bash
# Install linux-zen (better than standard, includes low-latency patches)
sudo pacman -S linux-zen linux-zen-headers

# Or install linux-lts (long-term support)
sudo pacman -S linux-lts linux-lts-headers
```

**Install low-latency kernel (Ubuntu / Debian):**
```bash
# Install low-latency kernel
sudo apt install linux-lowlatency linux-lowlatency-headers

# Or real-time kernel
sudo apt install linux-rt linux-rt-headers
```

**Install low-latency kernel (Fedora):**
```bash
# Install real-time kernel
sudo dnf install kernel-rt kernel-rt-devel
```

**After installing:**
- Reboot and select new kernel from boot menu
- Verify: `uname -r` should show kernel name

### Disable CPU Power Saving

**Disable CPU idle states:**
```bash
# Add kernel parameter
sudo vim /etc/default/grub

# Add to GRUB_CMDLINE_LINUX:
GRUB_CMDLINE_LINUX="... intel_idle.max_cstate=0 processor.max_cstate=1"

# Update GRUB
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

**Warning:** This increases power consumption and heat.

### Minimize Background Processes

**Disable unnecessary services:**
```bash
# Check running services
systemctl --user list-units --type=service --state=running

# Disable unnecessary services
systemctl --user disable service-name
```

**Common services to disable for audio:**
- Bluetooth (if not using)
- NetworkManager (if not needed during recording)
- Update services (temporarily)

---

## 🧪 Testing Latency

### Measure Latency

**Use built-in tools:**
```bash
# Check PipeWire latency
pw-metadata | grep latency

# Check buffer settings
pw-dump | grep -A 5 "clock"
```

### Use Audio Latency Test

**Install test tools:**
```bash
# Arch/CachyOS
sudo pacman -S jack2-tools

# Ubuntu/Debian
sudo apt install jack-tools

# Fedora
sudo dnf install jack-audio-connection-kit-tools
```

**Test latency:**
```bash
# Run latency test
jack_latency

# Or use PipeWire
pw-jack jack_latency
```

### Manual Test

**Simple test:**
1. Connect microphone
2. Enable monitoring in audio app
3. Speak into microphone
4. Listen for delay in headphones

**Expected results:**
- **<5ms**: Excellent (professional)
- **5-10ms**: Very good (low latency)
- **10-20ms**: Good (acceptable)
- **>20ms**: Noticeable delay

---

## 🔧 Troubleshooting

### Audio Dropouts

**Symptoms:**
- Clicks and pops
- Audio cutting out
- Stuttering

**Solutions:**

1. **Increase buffer size:**
   ```ini
   # In pipewire config
   default.clock.quantum = 256  # Increase from 128
   ```

2. **Check CPU usage:**
   ```bash
   # Monitor CPU
   htop
   
   # If CPU is maxed out, increase buffer size
   ```

3. **Disable CPU frequency scaling:**
   ```bash
   sudo cpupower frequency-set -g performance
   ```

4. **Close unnecessary applications**

### High Latency

**Symptoms:**
- Noticeable delay
- Latency test shows high values

**Solutions:**

1. **Decrease buffer size:**
   ```ini
   # In pipewire config
   default.clock.quantum = 64  # Decrease from 128
   ```

2. **Check real-time priority:**
   ```bash
   # Verify real-time is enabled
   ulimit -r
   # Should show 95, not -1
   ```

3. **Verify audio group membership:**
   ```bash
   groups | grep audio
   ```

4. **Check kernel:**
   ```bash
   # Use low-latency or real-time kernel
   uname -r
   ```

### No Audio Output

**Symptoms:**
- No sound from speakers/headphones
- Applications can't find audio device

**Solutions:**

1. **Check PipeWire status:**
   ```bash
   systemctl --user status pipewire pipewire-pulse
   ```

2. **Restart PipeWire:**
   ```bash
   systemctl --user restart pipewire pipewire-pulse wireplumber
   ```

3. **Check audio devices:**
   ```bash
   # List devices
   pw-cli list-objects | grep -i audio
   
   # Or use pavucontrol
   pavucontrol
   ```

4. **Verify default device:**
   ```bash
   # Set default device
   pactl set-default-sink device-name
   ```

### Applications Not Using Low Latency

**Symptoms:**
- Some apps still have high latency
- JACK apps not working

**Solutions:**

1. **Use pw-jack wrapper:**
   ```bash
   pw-jack application-name
   ```

2. **Set environment variable:**
   ```bash
   # Add to ~/.bashrc or ~/.zshrc
   export PIPEWIRE_LATENCY=128/48000
   ```

3. **Check application settings:**
   - Some apps have their own buffer settings
   - Look for "buffer size" or "latency" in preferences

### Real-Time Not Working

**Symptoms:**
- `ulimit -r` shows -1
- Audio dropouts persist

**Solutions:**

1. **Verify limits file:**
   ```bash
   # Check limits
   cat /etc/security/limits.d/99-audio.conf
   ```

2. **Check audio group:**
   ```bash
   # Verify membership
   groups | grep audio
   
   # Re-add if needed
   sudo usermod -aG audio $USER
   ```

3. **Log out and back in:**
   - Limits only apply after new login

4. **Check PAM configuration:**
   ```bash
   # Verify PAM uses limits
   grep -r "pam_limits" /etc/pam.d/
   ```

---

## 📝 Summary

This guide covered achieving low-latency audio with PipeWire:

1. **Installing PipeWire** - Setup and enable PipeWire
2. **Real-time scheduling** - Enable real-time priorities
3. **Buffer configuration** - Tune quantum and sample rate
4. **JACK compatibility** - Use JACK applications
5. **System optimization** - CPU, kernel, and services
6. **Testing** - Measure and verify latency
7. **Troubleshooting** - Common issues and solutions

**Key Takeaways:**
- Lower buffer sizes = lower latency but higher CPU usage
- Real-time scheduling is essential for low latency
- System optimization improves stability
- Test and adjust settings based on your hardware

**Recommended Settings:**
- **Quantum**: 128 frames (good balance)
- **Sample rate**: 48000 Hz (standard)
- **Real-time priority**: 95 (maximum)
- **CPU governor**: Performance mode

---

## 🔗 Next Steps

- **[Audio Configuration](Linux-Audio-Configuration)** - General audio setup
- **[PipeWire Guide](Linux-PipeWire-Guide)** - Complete PipeWire guide
- **[Professional Audio](Linux-Professional-Audio)** - Advanced audio production
- **[MIDI Configuration](Linux-MIDI-Configuration)** - MIDI setup
- **ArchWiki Professional Audio**: https://wiki.archlinux.org/title/Professional_audio
- **ArchWiki PipeWire**: https://wiki.archlinux.org/title/PipeWire

---

## ⚠️ Important Notes

### Trade-offs

**Lower latency comes with trade-offs:**
- **Higher CPU usage**: Smaller buffers require more processing
- **More dropouts**: System must be powerful enough
- **Increased power consumption**: Performance mode uses more power
- **System instability**: Real-time can cause issues if misconfigured

### When to Use Low Latency

**Use low latency for:**
- Music production and recording
- Live performance
- Real-time audio processing
- Professional audio work

**Standard latency is fine for:**
- General audio playback
- Video watching
- Casual gaming
- Voice calls

### Safety

**Real-time scheduling:**
- Can cause system instability if misconfigured
- Requires proper setup
- Test thoroughly before production use

---

*This guide covers Arch Linux, CachyOS, Ubuntu, Debian, Fedora, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

