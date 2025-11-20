# 📝 Linux LaTeX Guide

Complete beginner-friendly guide to LaTeX on Linux, covering Arch Linux, CachyOS, and other distributions including installation, document creation, and typesetting.

---

## 📋 Table of Contents

1. [LaTeX Installation](#latex-installation)
2. [Basic LaTeX Usage](#basic-latex-usage)
3. [LaTeX Editors](#latex-editors)
4. [Compiling Documents](#compiling-documents)
5. [Troubleshooting](#troubleshooting)

---

## 📦 LaTeX Installation

### Install LaTeX

**Arch/CachyOS:**

```bash
# Install TeX Live (full)
sudo pacman -S texlive-most texlive-lang

# Or minimal
sudo pacman -S texlive-core
```

**Debian/Ubuntu:**

```bash
sudo apt install texlive-full
```

**Fedora:**

```bash
sudo dnf install texlive-scheme-full
```

### Verify Installation

**Check LaTeX:**

```bash
# Check version
pdflatex --version

# Check installation
tlmgr --version
```

---

## 📄 Basic LaTeX Usage

### Create Document

**Basic document:**

```latex
\documentclass{article}
\begin{document}
Hello, World!
\end{document}
```

### Compile Document

**Generate PDF:**

```bash
# Compile to PDF
pdflatex document.tex

# Or use xelatex
xelatex document.tex
```

---

## ✏️ LaTeX Editors

### TeXstudio

**Install TeXstudio:**

```bash
# Arch/CachyOS
sudo pacman -S texstudio

# Launch
texstudio
```

### Overleaf (Online)

**Use Overleaf:**

- Visit https://www.overleaf.com/
- Create account
- Start writing

---

## 🔨 Compiling Documents

### Basic Compilation

**Compile:**

```bash
# PDFLaTeX
pdflatex document.tex

# XeLaTeX
xelatex document.tex

# LuaLaTeX
lualatex document.tex
```

### Bibliography

**Use BibTeX:**

```bash
# Compile with bibliography
pdflatex document.tex
bibtex document
pdflatex document.tex
pdflatex document.tex
```

---

## 🔧 Troubleshooting

### LaTeX Not Found

**Check installation:**

```bash
# Check LaTeX
which pdflatex

# Install if missing
sudo pacman -S texlive-core
```

### Compilation Errors

**Check errors:**

```bash
# View log file
cat document.log

# Fix errors in .tex file
# Recompile
```

---

## 📝 Summary

This guide covered LaTeX installation, document creation, and compilation for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Office Software](Linux-Office-Software)** - Office applications
- **[Text Editors](Linux-Text-Editors)** - Text editors
- **LaTeX Project**: https://www.latex-project.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

