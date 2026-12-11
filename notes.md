# Cross-Compilation & Deployment Guide

## 1. Source Toolchain

```bash
export PATH="/full/path/to/bootlin-toolchain/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-
```

## 2. Verify Toolchain Path

Check if the toolchain path is properly sourced by executing:

```bash
${CROSS_COMPILE}gcc --version
```

## 3. Build the Project

Navigate to the root directory where the `Makefile` is located and run:

```bash
make CROSS_COMPILE=aarch64-linux-
```

## 4. Copy Binary to Hardware via SSH

Transfer the compiled `hello` binary and `libmessage.so` to the target device using `scp`:

```bash
scp hello <user>@<target-ip>:/path/to/destination/
```

*(Optional)* Connect to the target hardware over SSH:

```bash
ssh <user>@<target-ip>
```

## 5. Execute Binary on Hardware

Navigate to the destination directory on the target hardware and run:

```bash
LD_LIBRARY_PATH=. ./hello
```
