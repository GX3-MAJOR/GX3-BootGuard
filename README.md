# GX3 BootGuard (`v1.0.0`)

![Android 10-17](https://img.shields.io/badge/Android-10--17-00E5A3?style=flat-square)
![Zero Config](https://img.shields.io/badge/Setup-Zero--Config%20Auto-0EA5E9?style=flat-square)

Automatic Verified Boot, lock state, verity, AVB & VBMeta digest guard for **Magisk, KernelSU, KernelSU Next, and APatch**.

## Highlights
- **6-Stage Automatic Digest Resolver** (manual override → SUSFS → legacy file → live prop → hardware `vbmeta` partition SHA-256 fallback).
- **SUSFS Auto-Sync** keeps `VerifiedBootHash.txt` and `ro.boot.vbmeta.digest` aligned.
- **Full Boot & Trace Guard**: normalizes `verifiedbootstate`, `flash.locked`, `vbmeta.device_state`, `veritymode`, warranty/debug flags, and recovery bootmode traces.
- **Safe Uninstall**: backs up original values and restores them cleanly on removal.
- **Minimal 1-Screen Cockpit WebUI** (100% auto, optional manual hash sheet).

## Installation
1. Download `GX3-BootGuard-v1.0.0.zip` from [Releases](https://github.com/GX3-MAJOR/GX3-BootGuard/releases/latest).
2. Flash in **Magisk** (Official / Canary / Alpha / Kitsune Mask), **KernelSU / KernelSU Next**, **SukiSU / SukiSU Ultra / Nova**, **ReSukiSU (BakaSU)**, **KowSU**, **RKSU**, **MKSU**, **APatch**, or **FolkPatch**.
3. Reboot your device.

## Support
- **Community & Updates:** https://t.me/GreatGamingGurus
- **Private / Custom Work:** https://t.me/GX3_MAJOR
