# OpenWrt

The [signed feed](https://steer-org.github.io/steer/) targets **OpenWrt 25.12.5, x86/64**. The APK architecture is `x86_64`. Check the release and target in `ubus call system board` on the router first. Kernel packages must match the installed firmware.

## Install from the signed feed

Use a local administrator session. The following steps add a signing key and repository. Compare the checksum with the [public key in this repository](../keys/steer-apk.pem) before trusting it.

```sh
feed=https://steer-org.github.io/steer/openwrt/25.12.5/x86_64
wget -O /tmp/steer-apk.pem "$feed/steer-apk.pem"
sha256sum /tmp/steer-apk.pem
```

Expected SHA-256 of the PEM file:

```text
26ea598c23daedaf7580f6fb6433a511987dbaae8bb80b4f34c12b45475ee2fc
```

Stop if the value differs. If you already use `customfeeds.list` for Steer, keep a single entry for this URL. Otherwise, in the same shell:

```sh
cp /tmp/steer-apk.pem /etc/apk/keys/steer-apk.pem
printf '%s\n' "$feed/packages.adb" > /etc/apk/repositories.d/steer.list
apk update
apk add steer luci-app-steer
```

For Simplified Chinese, add `luci-i18n-steer-zh-cn`. The feed includes the SagerNet sing-box APK re-signed with the project key. Keep APK signature verification enabled.

## First connection

1. Back up `/etc/config/steer`. Keep another path to the router in case a routing change disconnects your session.
2. Open **Services → Steer** in LuCI. Review the DNS resolver and probe targets. The [factory configuration](../steer/files/etc/config/steer) starts disabled with a direct default route.
3. Configure a node and route if needed. Add [specific rules](CONFIGURATION.md#openwrt-uci) before the default. Start with one client or domain.
4. Save, enable and apply. Check the overview, then test from an actual LAN client. A router-originated probe does not reproduce that client’s source address.

For CLI administration, edit the UCI file or commit the intended UCI changes first. Validate the saved file before activating it.

```sh
steer validate && steer apply
steer status
steer health
logread -e steer
```

To disable routing, turn Steer off in LuCI and apply. From the CLI, set `option enabled '0'` in `config steer 'main'` and apply the saved file. Check for other pending UCI edits before committing.

## Per-device rules

Place this example before the default rule to select direct routing for a particular client. Replace the sample MAC with the address visible to the router. The DNS and route IDs come from the factory configuration.

```uci
config rule 'client_direct'
    list source_mac_address '02:00:00:00:00:10'
    option dns_profile 'direct_dns'
    option route 'direct'
```

If a private Wi-Fi address changes, or the client sits behind another router, verify what the gateway actually sees. An upstream DNS forwarder can also obscure the original client.

## Operations

- **Subscriptions.** The package schedules a check every 15 minutes through cron. Downloaded nodes live under `/etc/steer/subscription-nodes`. Review `steer subscription status` if a source stops updating.
- **Runtime.** procd supervises the service. sing-box handles the TUN interface and Steer installs supporting nftables rules. Check for conflicts with other traffic managers before enabling.
- **Diagnostics.** The current LuCI interface includes connections and logs. The development CLI also exposes `steer telemetry` and `steer logs`. Use the CLI shipped with your package to check availability.
- **Recovery.** If applying fails, inspect the last apply result and logs. Restore your saved UCI backup and reapply if needed. Automatic recovery needs a previous working generation.
