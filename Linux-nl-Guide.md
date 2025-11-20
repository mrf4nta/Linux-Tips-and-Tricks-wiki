# 🔢 Linux nl Guide

Complete beginner-friendly guide to nl on Linux, covering Arch Linux, CachyOS, and other distributions including line numbering, text numbering, and file line counting.

---

## 📋 Table of Contents

1. [nl Basics](#nl-basics)
2. [Line Numbering](#line-numbering)
3. [Number Format](#number-format)
4. [Selective Numbering](#selective-numbering)
5. [Troubleshooting](#troubleshooting)

---

## 🔢 nl Basics

### Number Lines

**Basic usage:**

```bash
# Number lines
nl file.txt

# Numbers all lines
```

### From Input

**Pipe input:**

```bash
# Number from input
cat file.txt | nl

# Numbers piped input
```

---

## 📊 Line Numbering

### All Lines

**Number all:**

```bash
# Number all lines
nl file.txt

# Numbers every line
```

### Starting Number

**Start from:**

```bash
# Start from number
nl -v 10 file.txt

# -v = start value (starts from 10)
```

---

## 🎨 Number Format

### Format String

**Custom format:**

```bash
# Custom format
nl -n ln file.txt

# -n = number format (ln = left, no zero padding)
```

### Format Options

**Format types:**

```bash
# ln = left, no padding
nl -n ln file.txt

# rn = right, no padding
nl -n rn file.txt

# rz = right, zero padded
nl -n rz file.txt
```

---

## 🎯 Selective Numbering

### Only Numbered Lines

**Number only body:**

```bash
# Number only body lines
nl -b a file.txt

# -b = body numbering (a = all lines)
```

### Skip Empty Lines

**Skip blanks:**

```bash
# Skip empty lines
nl -b t file.txt

# -b t = skip empty lines
```

---

## 🔧 Troubleshooting

### nl Not Found

**Check installation:**

```bash
# nl is part of coreutils
# Usually pre-installed

# Check nl
which nl
```

---

## 📝 Summary

This guide covered nl usage, line numbering, and text numbering for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[cat Guide](Linux-cat-Guide)** - Display files
- **[head Guide](Linux-head-tail-Guide)** - View file beginnings
- **[Text Processing](Linux-Text-Processing)** - Text manipulation
- **nl Documentation**: `man nl`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

