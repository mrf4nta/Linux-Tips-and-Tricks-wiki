# 📄 Linux LibreOffice Guide

Complete beginner-friendly guide to LibreOffice on Linux, covering Arch Linux, CachyOS, and other distributions including Writer, Calc, Impress, and office suite configuration.

---

## 📋 Table of Contents

1. [LibreOffice Installation](#libreoffice-installation)
2. [LibreOffice Writer](#libreoffice-writer)
3. [LibreOffice Calc](#libreoffice-calc)
4. [LibreOffice Impress](#libreoffice-impress)
5. [Other Components](#other-components)
6. [Troubleshooting](#troubleshooting)

---

## 📦 LibreOffice Installation

### Install LibreOffice

**Arch/CachyOS:**

```bash
# Install LibreOffice
sudo pacman -S libreoffice-fresh

# With all languages
sudo pacman -S libreoffice-fresh libreoffice-fresh-*

# Or stable version
sudo pacman -S libreoffice-still
```

**Debian/Ubuntu:**

```bash
sudo apt install libreoffice
```

**Fedora:**

```bash
sudo dnf install libreoffice
```

### Launch LibreOffice

**Start applications:**

```bash
# Writer
libreoffice --writer

# Calc
libreoffice --calc

# Impress
libreoffice --impress

# Or from application menu
```

---

## 📝 LibreOffice Writer

### Create Document

**New document:**

1. **File** → **New** → **Text Document**
2. **Start** typing
3. **Format** text

### Formatting

**Text formatting:**

1. **Select** text
2. **Format** toolbar
3. **Apply** styles

---

## 📊 LibreOffice Calc

### Create Spreadsheet

**New spreadsheet:**

1. **File** → **New** → **Spreadsheet**
2. **Enter** data
3. **Use** formulas

### Formulas

**Basic formulas:**

```calc
=SUM(A1:A10)
=AVERAGE(B1:B10)
=IF(C1>100, "High", "Low")
```

---

## 📽️ LibreOffice Impress

### Create Presentation

**New presentation:**

1. **File** → **New** → **Presentation**
2. **Add** slides
3. **Insert** content

### Slides

**Manage slides:**

1. **Insert** → **Slide**
2. **Format** slide
3. **Add** animations

---

## 📑 Other Components

### Draw

**Vector graphics:**

```bash
libreoffice --draw
```

### Base

**Database:**

```bash
libreoffice --base
```

### Math

**Formula editor:**

```bash
libreoffice --math
```

---

## 🔧 Troubleshooting

### LibreOffice Not Starting

**Check installation:**

```bash
# Reinstall LibreOffice
sudo pacman -S libreoffice-fresh

# Check errors
libreoffice --verbose
```

### Font Issues

**Install fonts:**

```bash
# Install Microsoft fonts
sudo pacman -S ttf-ms-fonts

# Refresh font cache
fc-cache -fv
```

---

## 📝 Summary

This guide covered LibreOffice installation and usage for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Office Software](Linux-Office-Software)** - Office applications
- **[Fonts and Themes](Linux-Fonts-and-Themes)** - Font setup
- **LibreOffice**: https://www.libreoffice.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

