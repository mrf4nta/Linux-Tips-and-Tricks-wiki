# 📦 Linux Git Guide

Complete beginner-friendly guide to Git on Linux, covering Arch Linux, CachyOS, and other distributions including installation, basic usage, branching, and version control.

---

## 📋 Table of Contents

1. [Git Installation](#git-installation)
2. [Git Configuration](#git-configuration)
3. [Basic Git Commands](#basic-git-commands)
4. [Branching](#branching)
5. [Remote Repositories](#remote-repositories)
6. [Troubleshooting](#troubleshooting)

---

## 📦 Git Installation

### Install Git

**Arch/CachyOS:**

```bash
# Install Git
sudo pacman -S git

# With GUI tools
sudo pacman -S git git-gui gitk
```

**Debian/Ubuntu:**

```bash
sudo apt install git
```

**Fedora:**

```bash
sudo dnf install git
```

### Verify Installation

**Check Git:**

```bash
# Check version
git --version

# Check configuration
git config --list
```

---

## ⚙️ Git Configuration

### Initial Setup

**Configure Git:**

```bash
# Set user name
git config --global user.name "Your Name"

# Set email
git config --global user.email "your.email@example.com"

# Set default editor
git config --global core.editor vim
```

### View Configuration

**Check settings:**

```bash
# List all config
git config --list

# Check specific setting
git config user.name
```

---

## 📝 Basic Git Commands

### Initialize Repository

**Create repository:**

```bash
# Initialize repo
git init

# Or clone existing
git clone https://github.com/user/repo.git
```

### Basic Workflow

**Common commands:**

```bash
# Check status
git status

# Add files
git add file.txt
git add .  # All files

# Commit
git commit -m "Commit message"

# View history
git log
```

---

## 🌿 Branching

### Create Branch

**Branch operations:**

```bash
# Create branch
git branch new-branch

# Switch branch
git checkout new-branch

# Or create and switch
git checkout -b new-branch
```

### Merge Branches

**Merge:**

```bash
# Switch to main branch
git checkout main

# Merge branch
git merge new-branch
```

---

## 🌐 Remote Repositories

### Add Remote

**Connect to remote:**

```bash
# Add remote
git remote add origin https://github.com/user/repo.git

# View remotes
git remote -v
```

### Push/Pull

**Sync with remote:**

```bash
# Push to remote
git push origin main

# Pull from remote
git pull origin main
```

---

## 🔧 Troubleshooting

### Git Errors

**Common issues:**

```bash
# Check Git status
git status

# View Git log
git log --oneline

# Reset changes
git reset --hard HEAD
```

### Merge Conflicts

**Resolve conflicts:**

1. **Open** conflicted file
2. **Edit** to resolve
3. **Add** file
4. **Commit** merge

---

## 📝 Summary

This guide covered Git installation, configuration, and basic usage for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Development Environment](Linux-Development-Environment)** - Development setup
- **[VS Code Guide](Linux-VS-Code-Guide)** - VS Code setup
- **Git Documentation**: https://git-scm.com/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

