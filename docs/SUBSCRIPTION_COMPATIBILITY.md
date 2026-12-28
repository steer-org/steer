# Sources, subscriptions and sharing

Start with a **nodes-only** source when you want to keep your own routing rules. Choose **policy** mode only for a trusted sing-box configuration whose supported routes and DNS settings you want Steer to manage.

## Choose an input

| Input | Imported content |
| --- | --- |
| Individual links or newline-separated text | One node per supported link. Blank lines and lines starting with `#` are ignored. |
| Base64 text | The parser also tries decoding a wrapped list or supported document. |
| sing-box JSON | Supported outbounds as nodes, or a supported subset of routing, resolver and rule-set settings in policy mode. |
| Mihomo YAML or JSON | Supported entries in `proxies`. Steer does not import policy groups, DNS or rules from Mihomo or fetch its providers. |
| NekoBox | Supported `sn://config:` links. Check skipped-entry reports for incompatible settings. |

Use HTTPS for remote sources. A subscription URL can act as a credential. Avoid sharing it, including in issue reports or screenshots.

On macOS, **Sources** also accepts a local UTF-8 file up to 16 MiB. File sources refresh manually. Reselect the file after moving to another Mac. If the file is unreadable or provides no usable nodes, check the last successful inventory and the import report before applying.

## Ownership and refresh

Manually configured nodes live in your saved configuration. Downloaded nodes live in a separate per-source store. Steer attaches them before validation. Unchanged nodes keep stable IDs across refreshes. A removed node still referenced by a route can be retained as stale. Reassign that route before cleaning up the node.

Current policy imports can manage rule sets, routes, DNS profiles, rules and supported tunnel settings. Review conflicts when switching policy owners. On macOS, multiple sources can supply nodes, but only one can supply rules. A change of rule source does not transfer permission for incoming WireGuard connections. Local smart-switch policies stay local.

In canonical JSON, `auto_apply_nodes` defaults to true. `auto_apply_rules` is effective in `policy` mode and defaults to true in that mode. Turning both off pauses synchronization. A rule source can remain reserved even while disabled. UCI exposes a smaller set of source fields.

On Linux and OpenWrt, use the CLI to inspect and refresh a source named `office`:

```sh
steer subscription status
steer subscription update --id office
steer subscription nodes --id office
steer validate
steer status
```

Review the result and apply pending changes explicitly. On macOS, a sync while connected may apply an updated policy. Check the active configuration before assuming a new selection is in use.

## Share links

| Node | Accepted form and important limits |
| --- | --- |
| SOCKS, HTTP, HTTPS | Credential links. HTTPS maps to an HTTP outbound with TLS. |
| Shadowsocks | SIP002 or supported Base64 forms. Plugins are limited to `obfs-local` and `v2ray-plugin`. |
| VMess | Base64 JSON, including common v2rayN variants. Some socket settings cannot be exported. |
| VLESS | Links with supported transport, TLS or Reality settings. |
| Trojan | TCP, WebSocket, gRPC, HTTP and QUIC transports. |
| Hysteria | Requires upload and download bandwidth settings. |
| Hysteria2 | `hysteria2://` or `hy2://`. Supports Salamander obfuscation. |
| ShadowTLS | Versions 1–3. Versions 2 and 3 require a password. |
| TUIC | UUID and optional password, with supported UDP and congestion-control options. |
| AnyTLS | TCP links. |
| NaiveProxy | `naive+https://`. Requires a runtime with the relevant outbound support. |
| SSH | Password links. Keep private keys and host-key restrictions in structured configuration. |
| Tor | Manual configuration on compatible platforms. No share URI or macOS support. |

The parser rejects conflicting aliases, invalid booleans and unsupported URI options. An empty `pcs=` can be ignored, but certificate hashes cannot be substituted for public-key hashes. Local `domain_strategy` settings stay out of portable links and node fingerprints.

Exported links may include working credentials. Export rejects settings that cannot round-trip faithfully. For batch imports, review `skipped_reasons` before relying on the result.

[Parser](../go/internal/subscription/subscription.go) · [Exporter](../go/internal/subscription/export.go) · [Configuration](CONFIGURATION.md)
