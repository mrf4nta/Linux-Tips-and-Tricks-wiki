# 🦀 Linux Rust Guide

Complete beginner-friendly guide to Rust programming language on Linux, covering Arch Linux, CachyOS, and other distributions including installation, Cargo, and development.

---

## 📋 Table of Contents

1. [Rust Installation](#rust-installation)
2. [Cargo Package Manager](#cargo-package-manager)
3. [Rust Development](#rust-development)
4. [Troubleshooting](#troubleshooting)

---

## 📦 Rust Installation

### Install Rust

**Using rustup (recommended):**

```bash
# Install rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Reload shell
source ~/.cargo/env
```

**Arch/CachyOS (system package):**

```bash
# Install Rust
sudo pacman -S rust

# Install Cargo
sudo pacman -S cargo
```

### Verify Installation

**Check Rust:**

```bash
# Check version
rustc --version
cargo --version
```

---

## 📦 Cargo Package Manager

### Create Project

**New project:**

```bash
# Create project
cargo new my-project

# Or library
cargo new --lib my-lib
```

### Build and Run

**Cargo commands:**

```bash
# Build
cargo build

# Run
cargo run

# Test
cargo test

# Release build
cargo build --release
```

---

## 💻 Rust Development

### Hello World

**Basic program:**

```rust
fn main() {
    println!("Hello, World!");
}
```

### Dependencies

**Add dependencies:**

```toml
# Cargo.toml
[dependencies]
serde = "1.0"
```

---

## 🔧 Troubleshooting

### Rust Not Found

**Check installation:**

```bash
# Check Rust
which rustc
which cargo

# Install if missing
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### Compilation Errors

**Check errors:**

```bash
# Build with verbose output
cargo build --verbose

# Check Rust version
rustc --version
```

---

## 📝 Summary

This guide covered Rust installation, Cargo usage, and development for Arch Linux, CachyOS, and other distributions.

---

## 🔗 Next Steps

- **[Development Environment](Linux-Development-Environment)** - Development setup
- **[VS Code Guide](Linux-VS-Code-Guide)** - VS Code setup
- **Rust**: https://www.rust-lang.org/

---

*This guide covers Arch Linux, CachyOS, and other Linux distributions. For distribution-specific details, refer to your distribution's documentation.*

