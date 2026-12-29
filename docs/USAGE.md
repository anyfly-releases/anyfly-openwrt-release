# Use AnyFly for OpenWrt

[简体中文](USAGE.zh-CN.md) · [Installation](INSTALL.md) · [Home](../README.md)

## Make your first connection

1. Open LuCI on a trusted LAN, preferably over HTTPS. Open **Services → AnyFly** and enter your AnyFly email and password. The router administrator password is for LuCI only.
2. Check your **Plan**, remaining traffic and node count. Select **Sync now** after renewing or restoring a subscription.
3. In **Router → Capture scope → Managed networks**, select the bridge used by your device. Choose **Save and apply**. New installations select `br-lan` by default. If it is unavailable, deselect it and choose your LAN bridge.
4. Open **Devices**, choose **Allowlist**, select one connected phone or computer and choose **Save and apply**. Make sure it uses this router as its default gateway.
5. In **Nodes**, choose **Auto select** or pick one node. Return to **Dashboard**, choose **Smart** and select **Connect**.
6. Open a new website or start a sustained download on the selected device. In **Connections**, check the source address, destination, matched rule and actual outbound path. To check a proxy route, briefly switch to **Global**, start a new connection, then switch back.

## Choose which devices to manage

| Location | Scope |
| --- | --- |
| Devices → Allowlist | Capture only listed LAN devices. No devices are selected on first installation. |
| Devices → Blocklist | Capture all devices on the chosen networks except those listed. Review the scope before switching. |
| Router | Choose one or more LAN bridges or bridge VLANs. Configure UDP, DNS, TCP from the router and bypass networks. |
| Account → Account clients | Manage clients signed in to the account. Removing a client signs it out and leaves LAN Wi-Fi connected. |

To manage only IoT devices, select just `br-iot`. Other networks keep their normal forwarding. The same device list applies to every selected network. Logical networks on one bridge share a switch. The plugin lists active OpenWrt bridges and bridge VLANs such as `br-lan.45` without creating or modifying them.

A captured device follows the routing policy. Unmanaged devices always go direct. The default policy captures IPv4 and lets IPv6 go direct. Blocking public IPv6 requires MAC addresses for all listed devices.

## Choose a mode and node

| Dashboard selection | Effect on captured devices |
| --- | --- |
| Smart | Match enabled custom rules first, then subscription and geographic rules. |
| Global | Pause Smart rules and proxy eligible traffic. Local and management addresses still bypass capture. |
| Direct | Keep the capture scope and route directly through Core. |
| Disconnect | Stop capture and restore normal forwarding on the router. |

- **Nodes** — Select a latency value or **Untested** to time one node. **Test all** checks the whole list. Search or filter by group to test only visible nodes. Each batch tests up to six nodes in parallel. **Stop testing** cancels future batches. With an active plan and compatible engine, you can test before connecting without capturing LAN traffic. Results show latency in milliseconds. Select a group and then Auto select to limit the candidates. Pick one node to pin it.
- **Latency settings** — In **Settings → Core**, unified latency and concurrent TCP are on by default with a five-second timeout. Unified latency measures a request on a warmed connection when available, falling back to the first response. Local choices take precedence over subscription defaults.
- **Routing rules** — Open custom rules, add a condition and an action, then save. To try it, use `DOMAIN-SUFFIX`, `example.com` and `DIRECT`. Open a new connection in Smart mode and check the match. Remove the example afterwards. Global and Direct pause these rules.
- **Settings** — Manage Core, DNS, sniffing and external resources. Keep the default ports and the node DNS policy supplied by the service unless you need to change them. Disabling LAN DNS capture preserves private resolution for designated nodes. Saving Core changes can restart the engine and interrupt active connections. Check the save confirmation.

## Manage your subscription and updates

- **Plan** shows the last successful sync, usage, validity and profile metadata. Choose hourly, every six hours, daily or manual sync. One-time data packs have no monthly reset.
- If the plan expires, runs out of data or is suspended, follow the link to the web panel. Orders and payments are handled there. Sync and reconnect manually once service is restored.
- Click the version in the footer to check for plugin updates. Use the router package manager as described in the [installation guide](INSTALL.md). **Sync now** only refreshes your subscription.

## Troubleshoot

| Symptom | What to check |
| --- | --- |
| AnyFly is missing under Services | Run `ubus list anyfly`, check the installation and rpcd, sign back in to LuCI and refresh. |
| Tests time out on a new account | Some nodes may take a few minutes to become available after activation. Confirm that the plan is active and nodes are listed. Try **Test all** again after about five minutes. You can select any responsive node in the meantime. If all nodes still time out, run **Router → Diagnostics**. |
| Network interface unavailable | Restore the saved bridge or deselect it, choose an available network and save before reconnecting. |
| Cannot connect | Check the engine, subscription and selected devices. Open **Router → Diagnostics** to check bridges, ports, DNS and traffic capture. |
| Empty connections list | Confirm the router is connected and the device is in scope. Clear filters and resume refresh. Start a sustained IPv4 connection. Short requests may have finished already. |
| Empty logs | Temporarily select `info` under **Settings → Core → Log level**, save, then visit a website. Resume refresh and clear filters. Restore the previous level afterwards. |
| Unexpected route | **Router → Route preview** evaluates the IPv4 TCP draft and saved rules locally without sending requests. Check **Connections** to see the actual route. |

Profiles, account details and some logs may contain sensitive data. Hide credentials, node addresses and device details before asking for help. If you need to restore direct access, follow the [disable instructions](INSTALL.md).
