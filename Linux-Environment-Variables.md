# 🌍 Linux Environment Variables Guide

Complete beginner-friendly guide to environment variables on Linux, covering Arch Linux, CachyOS, and other distributions including setting variables, PATH configuration, and environment management.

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
- `EDITOR`: Default editor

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

# Make permanent
echo 'export PATH=$PATH:/path/to/directory' >> ~/.bashrc
```

### Check PATH

**View PATH:**

```bash
# View PATH
echo $PATH

# List directories
echo $PATH | tr ':' '\n'
```

---

## 📝 Common Variables

### Editor

**Set editor:**

```bash
# Set editor
export EDITOR=vim

# Or nano
export EDITOR=nano
```

### Language

**Set language:**

```bash
# Set language
export LANG=en_US.UTF-8

# Set locale
export LC_ALL=en_US.UTF-8
```

---

## 🔧 Troubleshooting

### Variable Not Set

**Check variable:**

```bash
# Check variable
echo $VARIABLE_NAME

# Check all variables
env

# Check in config
cat ~/.bashrc | grep VARIABLE_NAME
```

---

## 📝 Summary

This guide covered environment variables for Arch Linux, CachyOS, and other distributions, including setting, PATH, and common variables.

---

## 🔗 Next Steps

- **[Shell Configuration](Linux-Shell-Configuration)** - Shell setup
- **[Locale and Language](Linux-Locale-and-Language)** - Locale setup
- **[System Configuration](Linux-System-Configuration)** - System setup
- **ArchWiki Environment Variables**: https://wiki.archlinux.org/title/Environment_variables

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

