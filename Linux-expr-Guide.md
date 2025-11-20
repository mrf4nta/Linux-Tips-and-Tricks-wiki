# 🧮 Linux expr Guide

Complete beginner-friendly guide to expr on Linux, covering Arch Linux, CachyOS, and other distributions including arithmetic operations, string operations, and expression evaluation.

---

## 📋 Table of Contents

1. [expr Basics](#expr-basics)
2. [Arithmetic Operations](#arithmetic-operations)
3. [String Operations](#string-operations)
4. [Pattern Matching](#pattern-matching)
5. [Troubleshooting](#troubleshooting)

---

## 🧮 expr Basics

### Arithmetic

**Basic usage:**

```bash
# Addition
expr 5 + 3

# Output: 8
```

### Note on Spaces

**Important:**

```bash
# Spaces required around operators
expr 5 + 3    # Correct
expr 5+3      # Wrong (no spaces)

# Must have spaces around +, -, *, etc.
```

---

## ➕ Arithmetic Operations

### Basic Math

**Operations:**

```bash
# Addition
expr 10 + 5

# Subtraction
expr 10 - 5

# Multiplication (escape *)
expr 10 \* 5

# Division
expr 10 / 5

# Modulo
expr 10 % 3
```

---

## 📝 String Operations

### String Length

**Length:**

```bash
# String length
expr length "Hello World"

# Output: 11
```

### Substring

**Extract substring:**

```bash
# Substring
expr substr "Hello World" 1 5

# substr string start length
# Output: Hello
```

---

## 🔍 Pattern Matching

### Match Pattern

**Pattern match:**

```bash
# Match pattern
expr "Hello" : ".*"

# : = match operator
# Returns length if match
```

### Extract Match

**Get match:**

```bash
# Extract matched part
expr "Hello World" : "\(.*\) World"

# \( \) = capture group
# Output: Hello
```

---

## 🔧 Troubleshooting

### expr Not Found

**Check installation:**

```bash
# expr is part of coreutils
# Usually pre-installed

# Check expr
which expr
```

---

## 📝 Summary

This guide covered expr usage, arithmetic, string operations, and expression evaluation for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Bash Scripting Guide](Linux-Bash-Scripting-Guide)** - Scripting basics
- **[bc Guide](Linux-bc-Guide)** - Calculator
- **[awk Guide](Linux-sed-awk-Guide)** - Advanced text processing
- **expr Documentation**: `man expr`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

