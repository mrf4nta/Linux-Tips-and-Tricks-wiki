# 📦 Linux Node.js Guide

Complete beginner-friendly guide to Node.js on Linux, covering Arch Linux, CachyOS, and other distributions including installation, npm, and JavaScript development.

---

## 📋 Table of Contents

1. [Node.js Installation](#nodejs-installation)
2. [npm Package Management](#npm-package-management)
3. [Node.js Development](#nodejs-development)
4. [Troubleshooting](#troubleshooting)

---

## 📦 Node.js Installation

### Install Node.js

**Arch/CachyOS:**

```bash
# Install Node.js
sudo pacman -S nodejs npm

# Or use nvm (Node Version Manager)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
```

**Debian/Ubuntu:**

```bash
sudo apt install nodejs npm
```

**Fedora:**

```bash
sudo dnf install nodejs npm
```

### Verify Installation

**Check Node.js:**

```bash
# Check version
node --version
npm --version
```

---

## 📦 npm Package Management

### Install Packages

**Using npm:**

```bash
# Install package
npm install package-name

# Install globally
npm install -g package-name

# Install from package.json
npm install
```

### npm Configuration

**Configure npm:**

```bash
# Set registry
npm config set registry https://registry.npmjs.org/

# List packages
npm list

# Update packages
npm update
```

---

## 💻 Node.js Development

### Create Project

**Initialize project:**

```bash
# Create project
npm init

# Or with defaults
npm init -y
```

### Run Scripts

**Execute scripts:**

```bash
# Run script
npm run script-name

# Start application
npm start

# Run tests
npm test
```

---

## 🔧 Troubleshooting

### Node.js Not Found

**Check installation:**

```bash
# Check Node.js
which node
which npm

# Install if missing
sudo pacman -S nodejs npm
```

### Permission Errors

**Fix permissions:**

```bash
# Use nvm (recommended)
# Or configure npm prefix
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
```

---

## 📝 Summary

This guide covered Node.js installation, npm usage, and development setup for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Development Environment](Linux-Development-Environment)** - Development setup
- **[VS Code Guide](Linux-VS-Code-Guide)** - VS Code setup
- **Node.js**: https://nodejs.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

