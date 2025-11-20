# 🔢 Linux factor Guide

Complete beginner-friendly guide to factor on Linux, covering Arch Linux, CachyOS, and other distributions including prime factorization, number decomposition, and mathematical operations.

---

## 📋 Table of Contents

1. [factor Basics](#factor-basics)
2. [Prime Factorization](#prime-factorization)
3. [Multiple Numbers](#multiple-numbers)
4. [Large Numbers](#large-numbers)
5. [Troubleshooting](#troubleshooting)

---

## 🔢 factor Basics

### Factor Number

**Basic usage:**

```bash
# Factor number
factor 12

# Output: 12: 2 2 3
```

### Prime Number

**Prime check:**

```bash
# Prime number
factor 7

# Output: 7: 7
```

---

## 🔍 Prime Factorization

### Factorization

**Decompose number:**

```bash
# Factor number
factor 60

# Output: 60: 2 2 3 5
# Shows prime factors
```

### Understanding Output

**Output format:**

```bash
# Format: number: factor1 factor2 factor3 ...
factor 100

# Output: 100: 2 2 5 5
```

---

## 📊 Multiple Numbers

### Multiple Inputs

**Factor multiple:**

```bash
# Multiple numbers
factor 12 18 24

# Output:
# 12: 2 2 3
# 18: 2 3 3
# 24: 2 2 2 3
```

### From File

**Read from file:**

```bash
# Create file
echo "12" > numbers.txt
echo "18" >> numbers.txt

# Factor from file
factor < numbers.txt
```

---

## 🔢 Large Numbers

### Large Input

**Big numbers:**

```bash
# Large number
factor 1234567890

# Factors large numbers
```

### Limits

**Number limits:**

```bash
# Very large numbers may take time
# factor can handle most practical numbers
```

---

## 🔧 Troubleshooting

### factor Not Found

**Check installation:**

```bash
# factor is part of coreutils
# Usually pre-installed

# Check factor
which factor
```

---

## 📝 Summary

This guide covered factor usage, prime factorization, and number decomposition for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[bc Guide](Linux-bc-Guide)** - Calculator
- **[expr Guide](Linux-expr-Guide)** - Expression evaluation
- **factor Documentation**: `man factor`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

