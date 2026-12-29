# AnyFly for OpenWrt · 未见之地

[English](README.md) | [简体中文](README.zh-CN.md)

Official distribution of the AnyFly LuCI app for OpenWrt.

[Installation and upgrades](docs/INSTALL.md) · [User guide and troubleshooting](docs/USAGE.md)

**v0.1.0 requires an existing AnyFly Core for OpenWrt.** Both packages contain only the plugin. Check for `/usr/bin/anyfly-core-openwrt` and an `aarch64_generic` router before downloading.

[Browse releases](https://github.com/anyfly-releases/anyfly-openwrt-release/releases)

## Choose a package

Use the release notes to check which OpenWrt versions and device architectures
are supported.

| Router package manager | Package |
| --- | --- |
| apk | `.apk` for OpenWrt |
| opkg | `.ipk` for OpenWrt |

The APK here is an OpenWrt package. For Android phones, use the
[AnyFly Android releases](https://github.com/anyfly-releases/anyfly-android-release).

## Verify the download

Download the package and `SHA256SUMS` from the same release. Compare the
SHA-256 checksum of the file with the entry for its exact filename. If they
differ, discard the download. Follow the installation and upgrade instructions
for that version.

[AnyFly website](https://anyfly.net/) · [Desktop downloads](https://github.com/anyfly-releases/anyfly-desktop-release)
