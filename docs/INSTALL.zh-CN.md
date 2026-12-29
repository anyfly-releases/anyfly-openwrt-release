# 安装 AnyFly for OpenWrt

[English](INSTALL.md) · [返回首页](../README.zh-CN.md) · [使用说明](USAGE.zh-CN.md)

以下步骤适用于 **v0.1.0**，在路由器上以管理员身份执行。请先备份路由器配置，保留可独立访问的局域网管理入口。升级时先在仪表盘断开连接。

## 1. 确认兼容性

**本次仅提供 LuCI 插件。** 路由器必须另行预装兼容的 AnyFly Core for OpenWrt。桌面内核无法替代。若缺少内核，先联系提供固件或内核的服务方，不要继续安装。

```sh
ubus call system board
if command -v apk >/dev/null; then cat /etc/apk/arch; else opkg print-architecture; fi
ip link show br-lan
ls -l /usr/bin/anyfly-core-openwrt
df -h /overlay /tmp
```

确认软件包架构包含 `aarch64_generic`，主网络桥为 `br-lan`，内核文件属于 root 且可执行（权限 0755），存储空间充足。只看处理器是 ARM64 还不足以确定包是否兼容。

| 固件及包管理器 | 选择一个安装包 | 验证范围 |
| --- | --- | --- |
| OpenWrt 25.12.7 · apk | `luci-app-anyfly-0.1.0-r3.apk` | ARM64 虚拟机 |
| OpenWrt 24.10.8 · opkg | `luci-app-anyfly_0.1.0-r3_aarch64_generic.ipk` | SDK 构建与包内容检查 |

本版未在实体路由器上验证。若架构、固件或内核模块不匹配，请停止安装，勿强制忽略依赖。

## 2. 下载并校验

从[官方 v0.1.0 发布页](https://github.com/anyfly-releases/anyfly-openwrt-release/releases/tag/v0.1.0)下载对应安装包和同版本的 `SHA256SUMS`。将两者上传到路由器的 `/tmp`。无需下载源码压缩包。这里的 APK 用于 OpenWrt 路由器。

在路由器上运行以下命令。每次只校验本机对应的文件。

```sh
cd /tmp
if command -v apk >/dev/null; then
  pkg=luci-app-anyfly-0.1.0-r3.apk
else
  pkg=luci-app-anyfly_0.1.0-r3_aarch64_generic.ipk
fi
awk -v p="$pkg" '$2 == p {print}' SHA256SUMS | sha256sum -c -
```

只有输出显示**对应的完整文件名和 OK** 才能继续。否则删除下载文件并重新下载。校验和用于核对文件完整性，请始终确认下载来源。

## 3. 安装插件

仅执行适合你的**一组**命令。依赖项从与当前固件匹配的软件源安装。如果出现依赖或签名错误，先排查原因。

### OpenWrt 25.12.7

```sh
apk update &&
apk add luci-base ip-full kmod-nft-tproxy ca-bundle &&
apk --repositories-file /dev/null --no-network add --allow-untrusted /tmp/luci-app-anyfly-0.1.0-r3.apk
```

此独立包不在固件信任的软件源中。上面最后一条命令只对已核验的本地包放宽签名检查，并关闭该次操作的网络访问。不要全局关闭签名验证。

### OpenWrt 24.10.8

```sh
opkg update &&
opkg install luci-base ip-full kmod-nft-tproxy ca-bundle &&
opkg install /tmp/luci-app-anyfly_0.1.0-r3_aarch64_generic.ipk
```

## 4. 启动并检查

确认安装成功后执行。重启 rpcd 可能会短暂中断管理界面，重新登录即可。

```sh
/etc/init.d/rpcd restart
/etc/init.d/anyfly enable
/etc/init.d/anyfly restart
ubus list anyfly
```

最后一行应显示 `anyfly`。刷新 LuCI，打开 **服务 → AnyFly**，在页面底部核对版本号。启动服务后默认不接管设备。接下来按[首次连接](USAGE.zh-CN.md)选择一台设备验证。

## 升级、停用与卸载

- **升级**　先断开连接，保留原版本安装包和配置备份。选择匹配的新版本，重新校验并安装，随后重启服务。插件里的检查更新只提供版本提示。
- **恢复直连**　在仪表盘断开连接。若无法打开 LuCI，可通过独立管理入口执行 `/etc/init.d/anyfly stop`。如需保持停用，再执行 `/etc/init.d/anyfly disable`。
- **回退**　停用服务，卸载本次插件，按对应版本说明安装已验证的旧包，并按需恢复备份。
- **卸载**　先断开连接并在 **账号** 中退出登录，以撤销路由器会话并清除缓存订阅。停止并禁用服务，然后执行 `apk del luci-app-anyfly` 或 `opkg remove luci-app-anyfly`。单独安装的内核需单独管理。退出登录会保留本机设备标识与路由偏好。
