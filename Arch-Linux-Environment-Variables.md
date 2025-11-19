# 🌍 Arch Linux Environment Variables Guide

Complete beginner-friendly guide to environment variables on Arch Linux, including setting variables, PATH configuration, and environment management.

---

## 📋 Table of Contents

1. [Understanding Environment Variables](#understanding-environment-variables)
2. [Setting Variables](#setting-variables)
3. [PATH Configuration](#path-configuration)
4. [Common Variables](#common-variables)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding Environment Variables

### What are Environment Variables?

**Environment variables** store system configuration.

**Common variables:**
- `PATH`: Command search path
- `HOME`: User home directory
- `SHELL`: Default shell
- `LANG`: Language setting

---

## ⚙️ Setting Variables

### Temporary Setting

**Set for session:**

```bash
# Set variable
export VARIABLE_NAME=value

# Check
echo $VARIABLE_NAME
```

### Permanent Setting

**Set in shell config:**

```bash
# Bash
vim ~/.bashrc
export VARIABLE_NAME=value

# Zsh
vim ~/.zshrc
export VARIABLE_NAME=value
```

### System-wide

**Set for all users:**

```bash
# Edit profile
sudo vim /etc/profile

# Or environment
sudo vim /etc/environment
```

---

## 🛤️ PATH Configuration

### Add to PATH

**Add directory:**

```bash
# Add to PATH
export PATH=$PATH:/path/to/directory

# Or in bashrc
echo 'export PATH=$PATH:/path/to/directory' >> ~/.bashrc
```

### Check PATH

**View PATH:**

```bash
# Show PATH
echo $PATH

# List directories
echo $PATH | tr ':' '\n'
```

---

## 📝 Common Variables

### Language

**Set language:**

```bash
# Set locale
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
```

### Editor

**Set editor:**

```bash
# Set default editor
export EDITOR=vim
export VISUAL=vim
```

### Java

**Set JAVA_HOME:**

```bash
# Set Java home
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk
export PATH=$PATH:$JAVA_HOME/bin
```

---

## 🔧 Troubleshooting

### Variable Not Set

**Check configuration:**

```bash
# Check if set
echo $VARIABLE_NAME

# Reload shell config
source ~/.bashrc
```

---

## 📝 Summary

This guide covered environment variables, PATH, common variables, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux System Configuration](Arch-Linux-System-Configuration)** - System setup
- **[Arch Linux Shell Configuration](Arch-Linux-Shell-Configuration)** - Shell setup
- **ArchWiki Environment Variables**: https://wiki.archlinux.org/title/Environment_variables

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

