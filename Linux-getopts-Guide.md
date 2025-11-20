# ⚙️ Linux getopts Guide

Complete beginner-friendly guide to getopts on Linux, covering Arch Linux, CachyOS, and other distributions including built-in option parsing, shell option handling, and script argument parsing.

---

## 📋 Table of Contents

1. [getopts Basics](#getopts-basics)
2. [Option Parsing](#option-parsing)
3. [Options with Arguments](#options-with-arguments)
4. [Error Handling](#error-handling)
5. [Troubleshooting](#troubleshooting)

---

## ⚙️ getopts Basics

### Parse Options

**Basic usage:**

```bash
#!/bin/bash
while getopts "hv" opt; do
    case $opt in
        h)
            echo "Help"
            ;;
        v)
            VERBOSE=1
            ;;
    esac
done
```

### Option String

**Option format:**

```bash
# Option string: "hv"
# h = help flag
# v = verbose flag
```

---

## 🔧 Option Parsing

### Simple Options

**Basic flags:**

```bash
#!/bin/bash
while getopts "hv" opt; do
    case $opt in
        h) echo "Help message" ;;
        v) VERBOSE=1 ;;
        \?) echo "Invalid option" ;;
    esac
done
```

### Multiple Options

**Multiple flags:**

```bash
# Multiple options
while getopts "abc" opt; do
    case $opt in
        a) OPTION_A=1 ;;
        b) OPTION_B=1 ;;
        c) OPTION_C=1 ;;
    esac
done
```

---

## 📝 Options with Arguments

### Required Arguments

**Option with value:**

```bash
# Option with argument
while getopts "f:" opt; do
    case $opt in
        f)
            FILE=$OPTARG
            ;;
    esac
done

# Usage: script.sh -f filename.txt
```

### Optional Arguments

**Optional value:**

```bash
# Optional argument (GNU extension)
while getopts "f::" opt; do
    case $opt in
        f)
            FILE=${OPTARG:-default.txt}
            ;;
    esac
done
```

---

## ⚠️ Error Handling

### Invalid Options

**Handle errors:**

```bash
#!/bin/bash
while getopts "hv" opt; do
    case $opt in
        h) echo "Help" ;;
        v) VERBOSE=1 ;;
        \?)
            echo "Invalid option: -$OPTARG" >&2
            exit 1
            ;;
        :)
            echo "Option -$OPTARG requires argument" >&2
            exit 1
            ;;
    esac
done
```

---

## 🔧 Troubleshooting

### getopts Not Found

**Check installation:**

```bash
# getopts is built-in shell command
# Always available in bash

# Check bash
which bash
```

---

## 📝 Summary

This guide covered getopts usage, built-in option parsing, and script argument handling for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[getopt Guide](Linux-getopt-Guide)** - External option parser
- **[Bash Scripting Guide](Linux-Bash-Scripting-Guide)** - Scripting basics
- **getopts Documentation**: `man bash` (built-in)

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

