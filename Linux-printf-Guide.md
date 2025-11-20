# 📝 Linux printf Guide

Complete beginner-friendly guide to printf on Linux, covering Arch Linux, CachyOS, and other distributions including formatted output, text formatting, and advanced printing.

---

## 📋 Table of Contents

1. [Understanding printf](#understanding-printf)
2. [printf Basics](#printf-basics)
3. [Format Specifiers](#format-specifiers)
4. [Advanced Formatting](#advanced-formatting)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding printf

### What is printf?

**printf** prints formatted output.

**Features:**
- **Formatted output**: Control output format
- **Precision**: Set decimal places
- **Alignment**: Align text
- **Variables**: Format variables

**Why it matters:**
- **Scripting**: Better than echo for formatting
- **Data display**: Format data nicely
- **Reports**: Generate formatted reports

---

## 📝 printf Basics

### Basic Usage

**Print text:**

```bash
# Print text
printf "Hello, World!\n"

# Note: No automatic newline
```

### Format String

**With format:**

```bash
# Format string
printf "Name: %s\n" "John"

# %s: String
```

---

## 🔢 Format Specifiers

### Common Specifiers

**Format types:**

```bash
# String
printf "%s\n" "text"

# Integer
printf "%d\n" 42

# Float
printf "%f\n" 3.14

# Character
printf "%c\n" 'A'
```

### Width and Precision

**Control format:**

```bash
# Width
printf "%10s\n" "text"

# Right-aligned, 10 chars

# Precision
printf "%.2f\n" 3.14159

# 2 decimal places
```

---

## ⚡ Advanced Formatting

### Multiple Values

**Several values:**

```bash
# Multiple values
printf "Name: %s, Age: %d\n" "John" 25

# Multiple format specifiers
```

### Alignment

**Text alignment:**

```bash
# Left align
printf "%-10s\n" "text"

# Right align (default)
printf "%10s\n" "text"
```

---

## 🔧 Troubleshooting

### printf Errors

**Check syntax:**

```bash
# Verify format string
printf "%s\n" "test"

# Check format specifiers match arguments
```

---

## 📝 Summary

This guide covered printf usage, formatted output, and text formatting for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[echo Guide](Linux-echo-Guide)** - Text output
- **[Bash Scripting Guide](Linux-Bash-Scripting-Guide)** - Scripting
- **printf Documentation**: `man printf`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

