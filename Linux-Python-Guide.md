# 🐍 Linux Python Guide

Complete beginner-friendly guide to Python on Linux, covering Arch Linux, CachyOS, and other distributions including installation, virtual environments, package management, and development setup.

---

## 📋 Table of Contents

1. [Python Installation](#python-installation)
2. [Python Virtual Environments](#python-virtual-environments)
3. [Package Management](#package-management)
4. [Development Setup](#development-setup)
5. [Troubleshooting](#troubleshooting)

---

## 📦 Python Installation

### Install Python

**Arch/CachyOS:**

```bash
# Install Python
sudo pacman -S python python-pip

# Python 3 (default)
python --version

# Install development tools
sudo pacman -S python-setuptools python-wheel
```

**Debian/Ubuntu:**

```bash
sudo apt install python3 python3-pip
```

**Fedora:**

```bash
sudo dnf install python3 python3-pip
```

### Verify Installation

**Check Python:**

```bash
# Check version
python --version
python3 --version

# Check pip
pip --version
pip3 --version
```

---

## 🔄 Python Virtual Environments

### Create Virtual Environment

**Create venv:**

```bash
# Create virtual environment
python -m venv myenv

# Activate
source myenv/bin/activate

# Deactivate
deactivate
```

### Using virtualenv

**Alternative:**

```bash
# Install virtualenv
pip install virtualenv

# Create environment
virtualenv myenv

# Activate
source myenv/bin/activate
```

---

## 📦 Package Management

### Install Packages

**Using pip:**

```bash
# Install package
pip install package-name

# Install from requirements
pip install -r requirements.txt

# Upgrade package
pip install --upgrade package-name
```

### pip Configuration

**Configure pip:**

```bash
# Upgrade pip
pip install --upgrade pip

# List packages
pip list

# Show package info
pip show package-name
```

---

## 💻 Development Setup

### IDE Configuration

**VS Code:**

1. **Install** Python extension
2. **Select** interpreter
3. **Configure** debugger

### Project Structure

**Organize project:**

```
project/
├── venv/
├── src/
├── tests/
├── requirements.txt
└── README.md
```

---

## 🔧 Troubleshooting

### Python Not Found

**Check installation:**

```bash
# Check Python
which python
which python3

# Install if missing
sudo pacman -S python
```

### Package Installation Errors

**Fix permissions:**

```bash
# Use user install
pip install --user package-name

# Or use virtual environment
python -m venv venv
source venv/bin/activate
pip install package-name
```

---

## 📝 Summary

This guide covered Python installation, virtual environments, and development setup for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Development Environment](Linux-Development-Environment)** - Development setup
- **[VS Code Guide](Linux-VS-Code-Guide)** - VS Code setup
- **Python**: https://www.python.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

