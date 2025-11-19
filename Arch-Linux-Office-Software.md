# 📄 Arch Linux Office Software Guide

Complete beginner-friendly guide to office software on Arch Linux, including LibreOffice, document editors, spreadsheet applications, and presentation software.

---

## 📋 Table of Contents

1. [LibreOffice](#libreoffice)
2. [Alternative Office Suites](#alternative-office-suites)
3. [PDF Tools](#pdf-tools)
4. [Document Editors](#document-editors)
5. [Troubleshooting](#troubleshooting)

---

## 📝 LibreOffice

### Install LibreOffice

**Install suite:**

```bash
# Install LibreOffice
sudo pacman -S libreoffice-fresh

# With all languages
sudo pacman -S libreoffice-fresh libreoffice-fresh-*

# Or stable version
sudo pacman -S libreoffice-still
```

### LibreOffice Components

**Components:**

- **Writer**: Word processor
- **Calc**: Spreadsheet
- **Impress**: Presentations
- **Draw**: Vector graphics
- **Base**: Database
- **Math**: Formula editor

### Launch LibreOffice

**Start applications:**

```bash
# Writer
libreoffice --writer

# Calc
libreoffice --calc

# Impress
libreoffice --impress

# Or from menu
```

---

## 📊 Alternative Office Suites

### OnlyOffice

**Install OnlyOffice:**

```bash
# Install OnlyOffice
yay -S onlyoffice-bin

# Launch
onlyoffice-desktopeditors
```

### WPS Office

**Install WPS:**

```bash
# Install WPS Office
yay -S wps-office

# Launch
wps
```

### Calligra

**Install Calligra:**

```bash
# Install Calligra
sudo pacman -S calligra

# Launch
calligrawords
```

---

## 📑 PDF Tools

### PDF Viewers

**Install viewers:**

```bash
# Evince (GNOME)
sudo pacman -S evince

# Okular (KDE)
sudo pacman -S okular

# Zathura (lightweight)
sudo pacman -S zathura zathura-pdf-mupdf
```

### PDF Editing

**PDF tools:**

```bash
# PDFtk
sudo pacman -S pdftk

# Poppler tools
sudo pacman -S poppler

# PDF manipulation
sudo pacman -S qpdf
```

---

## ✍️ Document Editors

### Markdown Editors

**Markdown tools:**

```bash
# Typora
yay -S typora

# Mark Text
yay -S marktext

# ReText
sudo pacman -S retext
```

### LaTeX

**LaTeX suite:**

```bash
# Install TeX Live
sudo pacman -S texlive-most texlive-lang

# Editor
sudo pacman -S texmaker
```

---

## 🔧 Troubleshooting

### Font Issues

**Install fonts:**

```bash
# Install fonts
sudo pacman -S ttf-dejavu ttf-liberation

# Microsoft fonts
yay -S ttf-ms-fonts
```

### Compatibility Issues

**Install converters:**

```bash
# Document converters
sudo pacman -S unoconv
```

---

## 📝 Summary

This guide covered LibreOffice, alternative office suites, PDF tools, document editors, and troubleshooting.

---

## 🔗 Next Steps

- **[Arch Linux Multimedia](Arch-Linux-Multimedia)** - Multimedia
- **[Arch Linux Development Environment](Arch-Linux-Development-Environment)** - Development
- **ArchWiki Office Software**: https://wiki.archlinux.org/title/List_of_applications/Office

---

*This guide is based on the [ArchWiki](https://wiki.archlinux.org/). For the most up-to-date information, always refer to the official ArchWiki.*

