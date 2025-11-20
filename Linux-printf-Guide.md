# 📝 Linux printf Guide

Complete beginner-friendly guide to printf on Linux, covering Arch Linux, CachyOS, and other distributions including formatted output, string formatting, and output control.

---

## 📋 Table of Contents

1. [printf Basics](#printf-basics)
2. [Format Specifiers](#format-specifiers)
3. [String Formatting](#string-formatting)
4. [Numeric Formatting](#numeric-formatting)
5. [Troubleshooting](#troubleshooting)

---

## 📝 printf Basics

### Formatted Output

**Basic usage:**

```bash
# Formatted output
printf "Hello %s\n" "World"

# Output: Hello World
```

### Format String

**Format and arguments:**

```bash
# Format string with arguments
printf "Name: %s, Age: %d\n" "John" 30

# Output: Name: John, Age: 30
```

---

## 🎨 Format Specifiers

### Common Specifiers

**Basic formats:**

```bash
# %s = string
printf "%s\n" "Hello"

# %d = decimal integer
printf "%d\n" 42

# %f = floating point
printf "%f\n" 3.14
```

### Width and Precision

**Formatting:**

```bash
# Width
printf "%10s\n" "Hello"

# Precision
printf "%.2f\n" 3.14159

# Width and precision
printf "%10.2f\n" 3.14159
```

---

## 📄 String Formatting

### String Output

**String formats:**

```bash
# Basic string
printf "%s\n" "Hello World"

# Left align
printf "%-20s\n" "Hello"

# Right align
printf "%20s\n" "Hello"
```

### Padding

**String padding:**

```bash
# Zero padding
printf "%05d\n" 42

# Output: 00042

# Space padding
printf "%5d\n" 42

# Output:    42
```

---

## 🔢 Numeric Formatting

### Integer Formats

**Integer types:**

```bash
# Decimal
printf "%d\n" 42

# Octal
printf "%o\n" 42

# Hexadecimal
printf "%x\n" 42

# Uppercase hex
printf "%X\n" 42
```

### Floating Point

**Float formats:**

```bash
# Default float
printf "%f\n" 3.14

# Scientific notation
printf "%e\n" 3.14

# Shorter of %f or %e
printf "%g\n" 3.14
```

---

## 🔧 Troubleshooting

### printf Not Found

**Check installation:**

```bash
# printf is part of coreutils
# Usually pre-installed

# Check printf
which printf
```

---

## 📝 Summary

This guide covered printf usage, formatted output, and string formatting for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[echo Guide](Linux-echo-Guide)** - Text output
- **[Bash Scripting Guide](Linux-Bash-Scripting-Guide)** - Scripting basics
- **[Text Processing](Linux-Text-Processing)** - Text manipulation
- **printf Documentation**: `man printf`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*
