# 📊 Linux comm Guide

Complete beginner-friendly guide to comm on Linux, covering Arch Linux, CachyOS, and other distributions including comparing sorted files, finding common lines, and file comparison.

---

## 📋 Table of Contents

1. [Understanding comm](#understanding-comm)
2. [comm Basics](#comm-basics)
3. [Comparing Files](#comparing-files)
4. [Output Columns](#output-columns)
5. [Troubleshooting](#troubleshooting)

---

## 🎯 Understanding comm

### What is comm?

**comm** compares two sorted files line by line.

**Uses:**
- **Compare files**: Find differences
- **Common lines**: Find shared lines
- **Unique lines**: Find unique lines
- **File comparison**: Compare sorted files

**Why it matters:**
- **File comparison**: Compare sorted files
- **Data analysis**: Find common/unique data
- **Set operations**: Perform set operations

---

## 📊 comm Basics

### Compare Files

**Basic usage:**

```bash
# Compare files (must be sorted)
comm file1.txt file2.txt

# Shows three columns
```

### Output Format

**Three columns:**

```bash
# Column 1: Lines only in file1
# Column 2: Lines only in file2
# Column 3: Lines in both files
```

---

## 📄 Comparing Files

### Suppress Columns

**Hide columns:**

```bash
# Suppress column 1 (file1 only)
comm -1 file1.txt file2.txt

# Suppress column 2 (file2 only)
comm -2 file1.txt file2.txt

# Suppress column 3 (common lines)
comm -3 file1.txt file2.txt
```

### Common Lines Only

**Show common:**

```bash
# Only common lines
comm -12 file1.txt file2.txt

# -1 = suppress col1, -2 = suppress col2
```

---

## 📊 Output Columns

### Unique Lines

**File1 only:**

```bash
# Lines only in file1
comm -23 file1.txt file2.txt

# -2 = suppress col2, -3 = suppress col3
```

### All Unique

**All unique lines:**

```bash
# All unique lines (not common)
comm -3 file1.txt file2.txt | tr -d '\t'

# Shows lines in either file but not both
```

---

## 🔧 Troubleshooting

### Files Not Sorted

**Sort first:**

```bash
# Sort files first
sort file1.txt > file1.sorted.txt
sort file2.txt > file2.sorted.txt
comm file1.sorted.txt file2.sorted.txt
```

---

## 📝 Summary

This guide covered comm usage, file comparison, and set operations for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[diff Guide](Linux-diff-Guide)** - File differences
- **[sort Guide](Linux-sort-Guide)** - Sorting files
- **[uniq Guide](Linux-uniq-Guide)** - Remove duplicates
- **comm Documentation**: `man comm`

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

