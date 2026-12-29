# AnyFly for OpenWrt · 未见之地

[English](README.md) | [简体中文](README.zh-CN.md)

这里是 AnyFly 的 OpenWrt LuCI 插件官方发布仓库。

[安装与升级](docs/INSTALL.zh-CN.md) · [使用说明与故障排查](docs/USAGE.zh-CN.md)

**v0.1.0 仅提供插件，需预装 AnyFly Core for OpenWrt。** 下载前请确认路由器架构为 `aarch64_generic`，且已安装专用内核 `/usr/bin/anyfly-core-openwrt`。

[查看正式版本](https://github.com/anyfly-releases/anyfly-openwrt-release/releases)

## 选择安装包

请先阅读对应版本的发布说明，确认支持你的 OpenWrt 版本和设备架构。

| 路由器使用的包管理器 | 安装包格式 |
| --- | --- |
| apk | `.apk` |
| opkg | `.ipk` |

这里的 APK 适用于 OpenWrt 路由器。安卓手机请前往 [AnyFly Android 发布页](https://github.com/anyfly-releases/anyfly-android-release)。

## 校验下载文件

从同一版本下载插件安装包和 `SHA256SUMS`。计算安装包的 SHA-256 校验值，与清单中对应文件名的记录核对。若结果不一致，请丢弃该文件。校验通过后，按该版本的发布说明安装或升级。

[AnyFly 官网](https://anyfly.net/) · [桌面客户端下载](https://github.com/anyfly-releases/anyfly-desktop-release)
