# 🧮 Linux bc Guide

Complete beginner-friendly guide to bc on Linux, covering Arch Linux, CachyOS, and other distributions including calculator operations, mathematical calculations, and precision arithmetic.

---

## 📋 Table of Contents

1. [bc Installation](#bc-installation)
2. [bc Basics](#bc-basics)
3. [Interactive Mode](#interactive-mode)
4. [Script Mode](#script-mode)
5. [Troubleshooting](#troubleshooting)

---

## 📦 bc Installation

### Install bc

**Arch/CachyOS:**

```bash
# Install bc
sudo pacman -S bc
```

**Debian/Ubuntu:**

```bash
sudo apt install bc
```

**Fedora:**

```bash
sudo dnf install bc
```

---

## 🧮 bc Basics

### Simple Calculation

**Basic usage:**

```bash
# Calculate
echo "5 + 3" | bc

# Output: 8
```

### Multiple Operations

**Chain operations:**

```bash
# Multiple operations
echo "5 + 3 * 2" | bc

# Output: 11 (follows order of operations)
```

---

## 💻 Interactive Mode

### Start Calculator

**Interactive:**

```bash
# Start bc
bc

# Then type calculations:
# 5 + 3
# 10 * 2
# quit
```

### Scale (Decimal Places)

**Set precision:**

```bash
# In bc:
# scale=2
# 10 / 3
# Output: 3.33
```

---

## 📜 Script Mode

### From File

**Calculate from file:**

```bash
# Create script
echo "5 + 3" > calc.txt
echo "10 * 2" >> calc.txt

# Run script
bc calc.txt
```

### Inline Calculation

**One-liner:**

```bash
# Inline calculation
bc <<< "5 + 3"

# Output: 8
```

---

## 🔧 Troubleshooting

### bc Not Found

**Check installation:**

```bash
# Check bc
which bc

# Install if missing
sudo pacman -S bc
```

---

## 📝 Summary

This guide covered bc usage, calculator operations, and mathematical calculations for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[expr Guide](Linux-expr-Guide)** - Expression evaluation
- **[Bash Scripting Guide](Linux-Bash-Scripting-Guide)** - Scripting basics
- **bc Documentation**: `man bc`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

