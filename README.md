# Gleameu — Official Android APK Releases

This public repository distributes official signed Android APK releases for **Gleameu** (Customer & Seller apps).

> **Note:** This repository contains **release binaries and verification checksums only** (via GitHub Releases). It contains **no source code**.

## Apps Distributed

| App | Package Flavor | Purpose |
| :--- | :--- | :--- |
| **Gleameu Customer** | `sideload` | Browse stores & products, cart, checkout, and order tracking |
| **Gleameu Seller** | `sideload` | Manage storefront, products, inventory, and order fulfillment |

## How to Download & Install

1. Open the **[Releases](../../releases)** page and select the latest release tag (for example, `v1.0.0`).
2. Under **Assets**, download:
   - The APK you need (`gleameu-customer-vX.Y.Z-sideload.apk` and/or `gleameu-seller-vX.Y.Z-sideload.apk`)
   - `SHA256SUMS.txt`
3. Verify the APK checksum before installing (see below).
4. Transfer the verified APK to your Android device (or download it directly on Android) and tap to install.
   - If prompted, enable **Install unknown apps** for your browser or file manager in Android Settings.

## How to Verify `SHA256SUMS.txt`

Always verify that your downloaded APK matches the published SHA-256 digest before installing.

### macOS
```bash
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```
Or check a single APK directly:
```bash
shasum -a 256 gleameu-customer-vX.Y.Z-sideload.apk
```
Compare the output hash with the corresponding entry in `SHA256SUMS.txt`.

### Linux
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

### Windows (PowerShell)
```powershell
Get-FileHash .\gleameu-customer-vX.Y.Z-sideload.apk -Algorithm SHA256
```
Compare the resulting `Hash` (case-insensitive) against the matching line in `SHA256SUMS.txt`.

## Support & Security

If a checksum does not match, **do not install the APK** and re-download from the official GitHub Releases page.
