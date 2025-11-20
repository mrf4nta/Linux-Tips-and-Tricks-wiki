# 🖥️ Linux screen Guide

Complete beginner-friendly guide to screen on Linux, covering Arch Linux, CachyOS, and other distributions including terminal multiplexing, session management, and persistent terminals.

---

## 📋 Table of Contents

1. [screen Installation](#screen-installation)
2. [screen Basics](#screen-basics)
3. [Session Management](#session-management)
4. [Window Management](#window-management)
5. [Troubleshooting](#troubleshooting)

---

## 📦 screen Installation

### Install screen

**Arch/CachyOS:**

```bash
# Install screen
sudo pacman -S screen
```

**Debian/Ubuntu:**

```bash
sudo apt install screen
```

**Fedora:**

```bash
sudo dnf install screen
```

---

## 🖥️ screen Basics

### Start screen

**Basic usage:**

```bash
# Start screen
screen

# Opens new screen session
```

### Detach Session

**Detach:**

```bash
# Detach session
# Press: Ctrl+A then D

# Session continues running
```

---

## 🔄 Session Management

### List Sessions

**Show sessions:**

```bash
# List sessions
screen -ls

# Shows all screen sessions
```

### Reattach Session

**Reconnect:**

```bash
# Reattach session
screen -r

# Reconnects to detached session
```

---

## 🪟 Window Management

### Create Window

**New window:**

```bash
# In screen:
# Press: Ctrl+A then C

# Creates new window
```

### Switch Windows

**Navigate:**

```bash
# In screen:
# Ctrl+A then N - Next window
# Ctrl+A then P - Previous window
# Ctrl+A then 0-9 - Switch to window number
```

---

## 🔧 Troubleshooting

### screen Not Found

**Check installation:**

```bash
# Check screen
which screen

# Install if missing
sudo pacman -S screen
```

---

## 📝 Summary

This guide covered screen usage, terminal multiplexing, and session management for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[tmux Guide](Linux-tmux-screen-Guide)** - Modern terminal multiplexer
- **[tmux and screen Guide](Linux-tmux-screen-Guide)** - Combined guide
- **[Bash Scripting Guide](Linux-Bash-Scripting-Guide)** - Scripting basics
- **screen Documentation**: `man screen`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

