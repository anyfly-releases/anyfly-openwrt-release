# Install AnyFly for OpenWrt

[简体中文](INSTALL.zh-CN.md) · [Home](../README.md) · [User guide](USAGE.md)

These instructions cover **v0.1.1**. Run the commands as root on the router. Back up the configuration and keep a separate LAN management connection available. Disconnect on the Dashboard before upgrading.

## 1. Check compatibility

**This release contains only the LuCI plugin.** A compatible AnyFly Core for OpenWrt must already be installed separately. The desktop engine is incompatible. If the engine is missing, contact your firmware or engine provider before proceeding.

```sh
ubus call system board
if command -v apk >/dev/null; then cat /etc/apk/arch; else opkg print-architecture; fi
ip -br link
ls -l /usr/bin/anyfly-core-openwrt
df -h /overlay /tmp
```

Check for the `aarch64_generic` package architecture, an active LAN bridge or bridge VLAN, a root-owned executable with mode 0755 and enough free space. An ARM64 CPU alone does not establish package compatibility.

| Firmware and package manager | Choose one package | Tested on |
| --- | --- | --- |
| OpenWrt 25.12.7 · apk | `luci-app-anyfly-0.1.1-r1.apk` | ARM64 virtual machine |
| OpenWrt 24.10.8 · opkg | `luci-app-anyfly_0.1.1-r1_aarch64_generic.ipk` | SDK build and package inspection |

No physical router was tested. Stop if your architecture, firmware or kernel modules differ. Do not force incompatible dependencies.

## 2. Download and verify

Get the matching package and `SHA256SUMS` from the [official v0.1.1 release](https://github.com/anyfly-releases/anyfly-openwrt-release/releases/tag/v0.1.1). Upload both to `/tmp` on the router. Skip the source archives. This APK is for OpenWrt routers.

On the router, verify the single file selected for your system.

```sh
cd /tmp
if command -v apk >/dev/null; then
  pkg=luci-app-anyfly-0.1.1-r1.apk
else
  pkg=luci-app-anyfly_0.1.1-r1_aarch64_generic.ipk
fi
awk -v p="$pkg" '$2 == p {print}' SHA256SUMS | sha256sum -c -
```

Continue only if you see **the exact filename followed by OK**. Otherwise discard the files and download them again. Checksums verify file integrity. Always check the download source as well.

## 3. Install the plugin

Use **one** of the following blocks. Install dependencies from the feeds for your firmware. Investigate any dependency or signature errors before proceeding.

### OpenWrt 25.12.7

```sh
apk update &&
apk add luci-base ip-full kmod-nft-tproxy ca-bundle &&
apk --repositories-file /dev/null --no-network add --allow-untrusted /tmp/luci-app-anyfly-0.1.1-r1.apk
```

This standalone package comes from outside the firmware's trusted feeds. The last command relaxes signature checks only for the verified local package and blocks network access for that operation. Keep global signature verification enabled.

### OpenWrt 24.10.8

```sh
opkg update &&
opkg install luci-base ip-full kmod-nft-tproxy ca-bundle &&
opkg install /tmp/luci-app-anyfly_0.1.1-r1_aarch64_generic.ipk
```

## 4. Start and check the service

After installation succeeds, run these commands. Restarting rpcd may briefly interrupt LuCI. Sign in again if needed.

```sh
/etc/init.d/rpcd restart
/etc/init.d/anyfly enable
/etc/init.d/anyfly restart
ubus list anyfly
```

The last command should print `anyfly`. Refresh LuCI, open **Services → AnyFly** and check the version in the footer. Starting the service leaves LAN devices unselected by default. Follow the [user guide](USAGE.md) to test your first device.

## Upgrade, disable or remove

- **Upgrade** — Disconnect first. Keep your previous package and a configuration backup. Verify and install the new package, then restart the service. The update check in the plugin only reports availability.
- **Restore direct access** — Disconnect on the Dashboard. If LuCI is unreachable, use the separate management connection to run `/etc/init.d/anyfly stop`. To keep it disabled at boot, also run `/etc/init.d/anyfly disable`.
- **Roll back** — Stop and disable the service, remove this plugin, reinstall your verified previous package using its instructions and restore your backup as needed.
- **Remove** — Disconnect and sign out under **Account** to revoke the router session and clear the cached subscription. Stop and disable the service, then run `apk del luci-app-anyfly` or `opkg remove luci-app-anyfly`. Manage the separately installed engine independently. Signing out preserves the local device ID and routing preferences.
