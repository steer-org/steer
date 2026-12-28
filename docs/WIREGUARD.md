# WireGuard on macOS

Steer runs sing-box’s userspace WireGuard endpoint inside the existing packet tunnel. You do not need a separate WireGuard app. The Linux and OpenWrt adapters reject enabled managed tunnels.

## Import and route

1. In the [Mac app](MACOS.md), open WireGuard and import a `.conf` file or paste its contents. Review the addresses and peer networks before saving.
2. The importer can create a tunnel, a `wireguard` route pointing at it and an AllowedIPs rule before the default. Omit the rule if you want to select this route yourself by domain, destination or port.
3. Check your DNS settings separately. An imported `DNS=` field is advisory.
4. Save and apply. Stop any other client using the same peer identity. Check a known service on the remote network.

The importer accepts `PrivateKey`, `Address`, `ListenPort`, `MTU` and `DNS` under Interface. Peer fields include `PublicKey`, `PresharedKey`, `Endpoint`, `AllowedIPs` and `PersistentKeepalive`. Unsupported settings such as `PostUp`, `PostDown`, `Table` and `SaveConfig` cause an import error. Steer does not execute configuration scripts.

## What AllowedIPs means

A rule with `allowed_ips: true` references the selected tunnel’s current peer prefixes. The compiler expands them each time it builds the configuration.

- Do not combine it with `ip_match` or put it on the default rule.
- A `0.0.0.0/0` or `::/0` covers all remaining traffic in that address family. Check rule order before importing a full tunnel.
- Identical prefixes on different peers of a single tunnel are invalid. Overlapping networks on separate tunnels can produce warnings.
- For a switchable path, put the selector rule before any broader AllowedIPs match. Check that the selected peer permits the destination **and** its DNS server. See [smart switching](MACOS.md#smart-switching).

## Allow a peer to reach a service on this Mac

Incoming access is opt-in. In the tunnel editor, specify the peer source prefix, TCP or UDP, the destination port and the loopback service address and port. Limit each entry to the intended peer and service.

The local service must listen on the chosen loopback address or a compatible wildcard. It generally sees a loopback source. Keep its own authentication enabled. Unlisted inbound connections are rejected. This feature does not forward to other LAN hosts.

The importer normalizes local interface addresses to host prefixes (`/32` or `/128`). Keep remote networks in the peer’s AllowedIPs. Review any conversion shown in the preview.

### Example: share a development server

Suppose your Mac runs a development server on `127.0.0.1:8080` and your phone has the WireGuard address `10.8.0.42`. The phone must already have a route to the Mac’s tunnel address. On the Mac, confirm that the peer’s AllowedIPs cover the phone’s address.

Create one local access rule in the tunnel editor:

| Field | Value | Purpose |
| --- | --- | --- |
| Source | `10.8.0.42/32` | Match only the phone’s tunnel address |
| Network | `tcp` | Leave UDP closed |
| Tunnel port | `8080` | The port the phone connects to |
| Local target | `127.0.0.1:8080` | The service listening on the Mac |

Save and apply. On the phone, use the **Mac’s tunnel address** with port 8080. The loopback address belongs in the Mac’s rule only. With this rule alone, SSH and other unlisted services remain inaccessible through the tunnel. Keep application authentication enabled and remove the rule when you finish testing.

### What happens when a subscription changes?

Steer keeps local grants separate from the downloaded policy. An endpoint port change can preserve a grant. A replacement peer key or a change in which peer owns the permitted source addresses can invalidate it. If you see `LOCAL_ACCESS_REVIEW`, verify the peer and source range before granting access again.

The [rule compiler](../go/internal/compiler/wireguard.go) places a rejection rule after the local exceptions. The [subscription tests](../go/internal/subscription/policy_wireguard_access_test.go) check that remote data cannot grant access or transfer an existing grant to a replacement peer.

## Endpoint changes

An endpoint hostname must be resolvable through bootstrap DNS before the tunnel is available. The extension checks it shortly after startup and then about once a minute. It keeps the existing address if the result still includes it. A failed lookup leaves the existing value in use for a later retry.

Steer caches resolved addresses in `run/wireguard-endpoints.json` in the App Group. The original hostname stays in the saved configuration. When an address changes, the extension can rebuild the embedded core without dropping the outer VPN session. Existing connections can still break. A cached IP confirms a DNS lookup, not a handshake.

## Troubleshooting and privacy

Test in order: endpoint DNS, selected route, peer prefixes, remote gateway, destination service. For inbound access, check the peer source and the local listener separately. Redact private keys, preshared keys and peer addresses before sharing logs or configuration.

The [WireGuard tests](../go/internal/wireguard) include an optional two-endpoint exercise that does not create a host TUN interface.

```sh
cd go
STEER_WG_SING_BOX=/absolute/path/to/sing-box go test ./internal/wireguard -run TestNativeWireGuardRemoteAccess -count=1 -v
```

If the test reports `initialize cache-file: timeout` before a connection is established, check the test environment first. Both sing-box processes need independent cache paths and nonconflicting control listeners. The current test uses a shared state directory.
