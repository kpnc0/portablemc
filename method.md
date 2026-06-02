# Compiling PortableMC for Void Linux (musl)

This guide explains how to compile PortableMC into a binary targeting the musl C library, specifically for Void Linux.

## Prerequisites

You need the Rust toolchain and some system dependencies.

### On Void Linux (musl host)

If you are already running the musl version of Void Linux, you can install the required tools with:

```bash
sudo xbps-install -S base-devel rust cargo pkg-config openssl-devel
```

### On a glibc-based system (Cross-compiling)

If you are on a glibc-based system (like Void Linux glibc, Arch, or Ubuntu), you need to add the musl target and install the musl development files.

1.  **Add the target:**
    ```bash
    rustup target add x86_64-unknown-linux-musl
    ```

2.  **Install musl-tools:**
    - **Void Linux (glibc):** `sudo xbps-install -S musl-devel`
    - **Debian/Ubuntu:** `sudo apt-get install musl-tools`
    - **Arch Linux:** `sudo pacman -S musl`

3.  **OpenSSL for musl:**
    Since `portablemc` depends on OpenSSL via `reqwest`, you need a musl-compatible OpenSSL library. The easiest way is to let the `openssl-sys` crate build it from source by setting:
    ```bash
    export OPENSSL_DIR=/usr/local/musl # If you have a custom musl openssl
    # OR, if you want it to build from source (requires a C compiler and perl):
    export OPENSSL_STATIC=1
    ```
    Alternatively, on Void Linux glibc, you can install `musl-openssl-devel`.

## Building the CLI

The main binary is located in the `portablemc-cli` crate.

### Standard Build

To build the release binary for the musl target:

```bash
cargo build --release --package portablemc-cli --target x86_64-unknown-linux-musl
```

The resulting binary will be located at:
`target/x86_64-unknown-linux-musl/release/portablemc`

xpz4y_comment: I don't think the musl version would run properly?? Maybe worth  a try

### Using xtask (Recommended for Distribution)

The project includes an `xtask` to handle the distribution process, which ensures versioning and metadata are correctly embedded.

```bash
cargo xtask dist x86_64-unknown-linux-musl
```

This will build the binary and create a compressed archive in the `dist/` directory.

## Verification

You can verify that the resulting binary is a statically linked musl binary:

```bash
file target/x86_64-unknown-linux-musl/release/portablemc
```

The output should indicate `statically linked`. You can also check for shared library dependencies:

```bash
ldd target/x86_64-unknown-linux-musl/release/portablemc
```

It should output `not a dynamic executable` or show only the musl interpreter.

## Troubleshooting

### C Toolchain for musl

If you encounter linker errors while cross-compiling, you might need to tell Cargo to use `musl-gcc`. You can do this in `.cargo/config.toml` (there is one already in this repo) or by setting an environment variable:

```bash
export CARGO_TARGET_X86_64_UNKNOWN_LINUX_MUSL_LINKER=musl-gcc
```

The existing `.cargo/config.toml` in this repository provides an alias for `xtask`, so you can simply run `cargo xtask` as shown above.
