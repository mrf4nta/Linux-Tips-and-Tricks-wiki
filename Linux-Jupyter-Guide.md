# 📓 Linux Jupyter Guide

Complete beginner-friendly guide to Jupyter on Linux, covering Arch Linux, CachyOS, and other distributions including installation, notebooks, and data science setup.

---

## 📋 Table of Contents

1. [Jupyter Installation](#jupyter-installation)
2. [Jupyter Notebooks](#jupyter-notebooks)
3. [JupyterLab](#jupyterlab)
4. [Kernels](#kernels)
5. [Troubleshooting](#troubleshooting)

---

## 📦 Jupyter Installation

### Install Jupyter

**Arch/CachyOS:**

```bash
# Install Jupyter
pip install jupyter

# Or system package
sudo pacman -S jupyter-notebook
```

**Debian/Ubuntu:**

```bash
sudo apt install jupyter-notebook
```

**Fedora:**

```bash
sudo dnf install python3-jupyter
```

### Launch Jupyter

**Start Jupyter:**

```bash
# Launch Jupyter Notebook
jupyter notebook

# Or JupyterLab
jupyter lab
```

---

## 📓 Jupyter Notebooks

### Create Notebook

**New notebook:**

1. **Jupyter** opens in browser
2. **New** → **Python 3**
3. **Start** coding

### Notebook Cells

**Cell types:**

- **Code**: Execute code
- **Markdown**: Documentation
- **Raw**: Raw text

---

## 🧪 JupyterLab

### Install JupyterLab

**Install:**

```bash
# Install JupyterLab
pip install jupyterlab

# Launch
jupyter lab
```

### JupyterLab Features

**Features:**

- **File browser**: Navigate files
- **Terminal**: Integrated terminal
- **Extensions**: Add functionality

---

## 🔧 Kernels

### Install Kernels

**Python kernel:**

```bash
# Already included with Jupyter
# Python kernel is default
```

### Other Kernels

**Additional kernels:**

```bash
# R kernel
pip install rpy2

# Julia kernel
pip install IJulia
```

---

## 🔧 Troubleshooting

### Jupyter Not Starting

**Check installation:**

```bash
# Check Jupyter
jupyter --version

# Reinstall if needed
pip install --upgrade jupyter
```

### Browser Not Opening

**Manual access:**

```bash
# Get URL from terminal
# Copy URL to browser
# Usually: http://localhost:8888
```

---

## 📝 Summary

This guide covered Jupyter installation, notebooks, and JupyterLab for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Python Guide](Linux-Python-Guide)** - Python setup
- **[Scientific Computing](Linux-Scientific-Computing)** - Scientific tools
- **Jupyter**: https://jupyter.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

