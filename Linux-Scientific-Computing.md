# 🔬 Linux Scientific Computing Guide

Complete beginner-friendly guide to scientific computing on Linux, covering Arch Linux, CachyOS, and other distributions including Python scientific libraries, R, MATLAB alternatives, and data analysis tools.

---

## 📋 Table of Contents

1. [Python Scientific Libraries](#python-scientific-libraries)
2. [R Statistical Computing](#r-statistical-computing)
3. [MATLAB Alternatives](#matlab-alternatives)
4. [Data Analysis Tools](#data-analysis-tools)
5. [Troubleshooting](#troubleshooting)

---

## 🐍 Python Scientific Libraries

### NumPy

**Install NumPy:**

```bash
# Install NumPy
pip install numpy

# Or system package
sudo pacman -S python-numpy
```

### SciPy

**Install SciPy:**

```bash
# Install SciPy
pip install scipy

# Or system package
sudo pacman -S python-scipy
```

### Matplotlib

**Install Matplotlib:**

```bash
# Install Matplotlib
pip install matplotlib

# Or system package
sudo pacman -S python-matplotlib
```

### Pandas

**Install Pandas:**

```bash
# Install Pandas
pip install pandas

# Or system package
sudo pacman -S python-pandas
```

---

## 📊 R Statistical Computing

### Install R

**Arch/CachyOS:**

```bash
# Install R
sudo pacman -S r

# Install RStudio (optional)
yay -S rstudio-desktop-bin
```

**Debian/Ubuntu:**

```bash
sudo apt install r-base
```

**Fedora:**

```bash
sudo dnf install R
```

### Use R

**Launch R:**

```bash
# Launch R
R

# Or RStudio
rstudio
```

---

## 🧮 MATLAB Alternatives

### Octave

**Install Octave:**

```bash
# Install Octave
sudo pacman -S octave

# Launch
octave
```

### Scilab

**Install Scilab:**

```bash
# Install Scilab
yay -S scilab-bin
```

---

## 📈 Data Analysis Tools

### Jupyter

**Install Jupyter:**

```bash
# Install Jupyter
pip install jupyter

# Launch
jupyter notebook
```

### Spyder

**Install Spyder:**

```bash
# Install Spyder
sudo pacman -S spyder

# Launch
spyder
```

---

## 🔧 Troubleshooting

### Library Import Errors

**Check installation:**

```bash
# Check Python
python -c "import numpy; print(numpy.__version__)"

# Reinstall if needed
pip install --upgrade numpy
```

---

## 📝 Summary

This guide covered scientific computing tools for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Python Guide](Linux-Python-Guide)** - Python setup
- **[Development Environment](Linux-Development-Environment)** - Development
- **NumPy**: https://numpy.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

