# Configuration and first rule

Steer uses **schema 10**. Linux stores canonical JSON, OpenWrt stores UCI, and macOS edits the same model through the app. Use the [platform guide](SCOPE.md) for the installed release. Later releases can add fields without changing the schema number.

Start with the [Linux example](../linux/config.example.json) or the [OpenWrt defaults](../steer/files/etc/config/steer). Both leave routing disabled. Keep a private copy of any existing configuration before editing.

## Route one domain through a proxy

This example sends `example.com` and its subdomains through a SOCKS5 server and leaves the default route direct. **Replace `proxy.example.net` and port 1080** with a server you control before applying. These example values are suitable for offline validation only.

1. Create a SOCKS5 **node** called `edge`. A node holds the server address and authentication settings.
2. Create a **route** called `via_edge` pointing at that node. Rules refer to a route ID so you can change the server later.
3. Add a **rule** called `example` above the default rule. Match `domain:example.com`, select `via_edge` and choose your existing DNS profile.
4. Review the DNS path, validate, then enable and apply. Test a matching hostname and an unrelated hostname separately.

### Linux JSON

Starting from `config.example.json`, replace the three arrays with the corresponding arrays below. Keep the other top-level fields, including the `public` DNS profile. This excerpt is **not** a standalone file.

```json
{
  "nodes": [
    {"id": "edge", "enabled": true, "type": "socks", "version": 5,
     "server": "proxy.example.net", "server_port": 1080}
  ],
  "routes": [
    {"id": "direct", "enabled": true, "kind": "direct"},
    {"id": "block", "enabled": true, "kind": "block"},
    {"id": "via_edge", "enabled": true, "kind": "single", "node": "edge"}
  ],
  "rules": [
    {"id": "example", "enabled": true, "domain_match": ["domain:example.com"],
     "dns_profile": "public", "route": "via_edge"},
    {"id": "default", "enabled": true, "default": true,
     "dns_profile": "public", "route": "direct"}
  ]
}
```

Run `sudo steer validate --config /path/to/config.json` on a copy first. The live file is `/etc/steer/config.json`. Set `main.enabled` to `true` when ready. [Linux installation and activation](LINUX.md)

### OpenWrt UCI

Insert these sections **before** `config rule 'default'` in a copy of `/etc/config/steer`. The supplied UCI DNS profile is named `direct_dns`. Its name alone does not force the query route.

```uci
config node 'edge'
    option type 'socks'
    option server 'proxy.example.net'
    option server_port '1080'
    option version '5'

config route 'via_edge'
    option kind 'single'
    option node 'edge'

config rule 'example'
    list domain_match 'domain:example.com'
    option dns_profile 'direct_dns'
    option route 'via_edge'
```

Run `steer validate --config /tmp/steer.example` if that is where you saved the copy. To activate, make the same edits in the live configuration, enable Steer and follow the [OpenWrt guide](OPENWRT.md).

## Validation rules

- Use unique IDs beginning with a lowercase ASCII letter. Subsequent characters may be lowercase letters, digits, underscores or hyphens. The limit is 32 characters.
- Keep one enabled `direct` route and exactly one enabled default rule. The default has no match conditions and must be the last enabled rule.
- References must resolve to enabled objects. Do not put downloaded nodes or their subscription metadata in the hand-edited `nodes` array.
- Supply HTTPS URLs for `probe_direct`, `probe_proxy` and `speedtest_proxy`. Pick targets that you trust and can reach from your network.
- Set the bootstrap resolver to an IP address reachable directly. Bootstrap DNS resolves infrastructure names such as the server behind a DNS profile.
- On Linux and OpenWrt, `steer validate` checks the saved model and platform constraints. Applying also checks runtime compatibility. A valid configuration can still point to an unreachable server.

## Rules and routes

Steer evaluates enabled rules in order. Values within one list are alternatives. Conditions across different fields must all match. Put exceptions above broader rules.

| Field | Accepted examples or purpose |
| --- | --- |
| `domain_match` | `full:api.example.com` for one hostname, `domain:example.com` for a suffix, `regexp:` for a regular expression, `geosite:` for a category, or a plain keyword |
| `ip_match` | Destination CIDR or `geoip:` category |
| `source_ip_cidr`, `source_mac_address` | Client networks and visible MAC addresses. MAC matching is unavailable on macOS. |
| `network`, `protocol` | Network transport and detected application protocol |
| `port`, `port_range` | Destination ports and inclusive ranges such as `8000:8099` |
| `inbound`, `rule_set` | Local listener IDs and named rule sets |
| `allowed_ips` | Match the peer networks of a WireGuard route on macOS |

Use `steer geo-catalog --kind geosite` or `steer geo-catalog --kind geoip` to inspect installed categories. Remote rule sets are separate objects referenced by ID. Check that the download path works before depending on a remote set.

| Route kind | Behavior |
| --- | --- |
| `direct` | Connect without a proxy. |
| `block` | Compile a reject action for matching traffic and applicable DNS rules. |
| `single` | Use `node` or an ordered `nodes` pool. The optional `udp_node` or `udp_nodes` selects a separate UDP path. |
| `selector` | Choose from an ordered list of at least two distinct enabled direct, proxy or WireGuard route IDs. The first is the initial member. |
| `wireguard` | Use an enabled [macOS WireGuard tunnel](WIREGUARD.md). |

These are canonical JSON fields. The current [OpenWrt decoder](../go/internal/platform/openwrt/decode.go) accepts node lists but does not expose all selector or DNS group fields in UCI. Do not copy `members` or `selection` into a UCI route.

For a proxy pool, `selection` accepts `manual` or `auto`. A `detour` on a proxy route sends its connection through another enabled proxy route. Cycles are rejected. Selector members cannot themselves be selectors or carry separate UDP pools.

## DNS routing

On the 0.16 preview and current source, a query normally follows the primary traffic route. **Upgrading from 0.15.9 on macOS?** That build falls back to direct DNS. Set an explicit `query_route` if you want to keep a particular path.

The current lookup order is:

1. A matching local DNS group for the profile and traffic route. Its `exit` wins, or the group follows the traffic route if empty.
2. The profile’s explicit `query_route`.
3. The primary traffic route. A block action cannot transport queries.

Profiles support UDP, TCP, TLS, HTTPS, QUIC and HTTP/3. Group strategies include `manual`, `fallback` and `race`. Destination IPs, ports, network and protocol constraints cannot in general be evaluated at DNS lookup time. Check DNS and traffic separately. Applications using their own encrypted DNS may bypass the system resolver.

## Local listeners and kernel bypass

A `local_proxies` entry exposes a SOCKS, HTTP or mixed listener. A non-loopback listener requires both a username and password. Use a loopback address and an unused port, then reference its ID from `inbound` to give a local app a dedicated route.

Linux uses `main.bypass` and OpenWrt uses UCI options such as `bypass_iface` and `bypass_source_cidr` for kernel-level exceptions such as interfaces, source and destination CIDRs, port lists and IPv6 suffixes. Traffic excluded before it reaches sing-box cannot be steered by an ordinary rule. Inspect the [current fields](../go/internal/intent/model.go) before migrating an older `direct_bypass` configuration.

## Refresh and test

Use [subscription import](SUBSCRIPTION_COMPATIBILITY.md) to populate nodes before referencing them. On Linux or OpenWrt, check the saved policy and the active runtime separately.

```sh
steer subscription status
steer validate
steer status
steer health
steer probe --kind direct
steer probe --kind speedtest --node edge
steer probe --kind speedtest --route via_edge
```

The final two commands use the IDs above and require a real server. `--node` and `--route` are mutually exclusive and require `--kind speedtest`. Add `--download` only when you intend to transfer the whole response. A successful route probe tests that route, not whether a specific application matched the intended rule.

To undo this example, remove the `example` rule before removing `via_edge` and `edge`. Restore the original enabled state, validate, and apply.
