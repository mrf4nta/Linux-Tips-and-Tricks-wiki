# 🖥️ Linux tmux Guide

Complete beginner-friendly guide to tmux on Linux, covering Arch Linux, CachyOS, and other distributions including terminal multiplexing, session management, and window panes.

---

## 📋 Table of Contents

1. [tmux Installation](#tmux-installation)
2. [tmux Basics](#tmux-basics)
3. [Session Management](#session-management)
4. [Window and Pane Management](#window-and-pane-management)
5. [Troubleshooting](#troubleshooting)

---

## 📦 tmux Installation

### Install tmux

**Arch/CachyOS:**

```bash
# Install tmux
sudo pacman -S tmux
```

**Debian/Ubuntu:**

```bash
sudo apt install tmux
```

**Fedora:**

```bash
sudo dnf install tmux
```

---

## 🖥️ tmux Basics

### Start tmux

**Basic usage:**

```bash
# Start tmux
tmux

# Opens new tmux session
```

### Detach Session

**Detach:**

```bash
# Detach session
# Press: Ctrl+B then D

# Session continues running
```

---

## 🔄 Session Management

### List Sessions

**Show sessions:**

```bash
# List sessions
tmux ls

# Shows all tmux sessions
```

### Reattach Session

**Reconnect:**

```bash
# Reattach session
tmux attach

# Or
tmux a

# Reconnects to session
```

---

## 🪟 Window and Pane Management

### Create Window

**New window:**

```bash
# In tmux:
# Press: Ctrl+B then C

# Creates new window
```

### Split Panes

**Split window:**

```bash
# In tmux:
# Ctrl+B then % - Split vertically
# Ctrl+B then " - Split horizontally
```

---

## 🔧 Troubleshooting

### tmux Not Found

**Check installation:**

```bash
# Check tmux
which tmux

# Install if missing
sudo pacman -S tmux
```

---

## 📝 Summary

This guide covered tmux usage, terminal multiplexing, and session management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[screen Guide](Linux-screen-Guide)** - Alternative multiplexer
- **[tmux and screen Guide](Linux-tmux-screen-Guide)** - Combined guide
- **[Bash Scripting Guide](Linux-Bash-Scripting-Guide)** - Scripting basics
- **tmux Documentation**: `man tmux`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

