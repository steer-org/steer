# Steer

**Rule-based traffic routing for OpenWrt, Linux, and macOS.**

Steer lets you decide which connections go directly to their destination, which use a proxy or tunnel, and which to block. It turns your rules into a [sing-box](https://github.com/SagerNet/sing-box) configuration and manages the routing and DNS settings on each platform. On macOS, Steer also manages [WireGuard tunnels](docs/WIREGUARD.md) and lets you choose which local services a peer can reach.

[Install](#install) · [Write your first rule](docs/CONFIGURATION.md) · [Security](#security-and-access-control) · [Architecture](docs/ARCHITECTURE.md) · [Development](docs/DEVELOPMENT.md) · [Releases](https://github.com/steer-org/steer/releases)

## How routing works

Suppose you want to use a proxy for one domain and keep everything else direct. Create a proxy route, then add a domain rule above the default rule.

| Order | Match | Action |
| --- | --- | --- |
| 1 | `domain:example.com` | Send `example.com` and its subdomains through the proxy |
| 2 | Default | Connect directly |

Steer uses the first matching rule. On the current branch, DNS queries follow the selected route unless you override the resolver path. You can change the proxy behind a route without rewriting the rules that use it.

[See the complete example](docs/CONFIGURATION.md#route-one-domain-through-a-proxy) · [Check platform support](docs/SCOPE.md)

## Install

Choose the package for your platform. Releases can ship independently, so a newer macOS release may have no Linux or OpenWrt assets.

| Platform | Install | Manage |
| --- | --- | --- |
| **macOS** · Apple Silicon, macOS 13+ | [Homebrew or app bundle](docs/MACOS.md) | SwiftUI app and menu bar |
| **OpenWrt** · 25.12.5, x86/64 | [Signed APK feed](docs/OPENWRT.md) | LuCI under **Services → Steer**, or UCI and the CLI |
| **Linux** · systemd, x86_64 or aarch64 | [Binary archive](docs/LINUX.md) | JSON and the CLI, or the optional Qt client via `steerd` |

On a Mac, install the stable app with Homebrew and approve the network extension and VPN configuration when prompted.

```sh
brew tap steer-org/tap
brew install --cask steer-org/tap/steer
```

On OpenWrt and Linux, start with the supplied configuration. It leaves Steer disabled and uses a direct default route. Review your DNS resolver and test URLs before enabling it. Keep a way to reach the machine locally when changing a remote host or router.

## What you can configure

- **Traffic rules.** Match domains, IP prefixes, GeoSite or GeoIP categories, ports, protocols, or local proxy listeners. On routers, match a client by source address or MAC address.
- **Exits.** Use a single node, chain routes, choose a member of a group, or let sing-box test a pool of nodes. A separate pool can carry UDP traffic.
- **DNS.** Choose a resolver per rule, send its queries over a specific route, or use the local DNS group settings on macOS.
- **Sources.** Import node links, refresh subscriptions, or use a supported sing-box policy. Review what a source controls before enabling rule updates. [Import formats](docs/SUBSCRIPTION_COMPATIBILITY.md)
- **Diagnostics.** Check the active configuration, probe a node or route, and compare the result with a direct connection.

The guides describe the current 0.16 release and default branch. On macOS, Steer also provides [smart switching](docs/MACOS.md#smart-switching) for choosing an exit and [VPN On Demand](docs/MACOS.md#vpn-on-demand) for starting and stopping the tunnel. See [release differences](docs/SCOPE.md#release-channels) before choosing a build.

## Security and access control

On macOS, WireGuard encrypts traffic between peers. Steer separately controls access to services on your Mac. For example, you can let your phone reach a development server on your Mac without also granting it access to SSH.

- **Deny by default.** Steer rejects incoming WireGuard connections to local services unless a rule matches the source address range, protocol and port. The destination must be a loopback address on the Mac.
- **Local grants.** A policy subscription can update a tunnel’s endpoint, but it cannot grant access to local services. If a refresh replaces a peer’s public key, the replacement does not inherit the old grant.

[Configure access for one device](docs/WIREGUARD.md#example-share-a-development-server) · [Review the access policy tests](go/internal/subscription/policy_wireguard_access_test.go)

## Check a configuration

On Linux and OpenWrt, run these commands with permission to read the installed configuration. They leave the active routing policy unchanged.

```sh
steer version
steer validate
steer status
```

After reviewing the changes, run `steer apply` and then `steer health`. On macOS, use **Save and Apply** in the app. Saving alone leaves the current tunnel configuration in place.

## For developers

The [Go core](go/internal) validates the shared configuration model and compiles it for sing-box. Platform adapters handle interfaces, DNS, firewall rules, and service lifecycles. Steer manages each installation locally.

- [Architecture and apply lifecycle](docs/ARCHITECTURE.md)
- [Build, test, and contribute](docs/DEVELOPMENT.md)
- [WireGuard on macOS](docs/WIREGUARD.md)
- [Report a problem](https://github.com/steer-org/steer/issues) — include your platform, Steer version, and a minimal example with credentials and private URLs removed.

## License

[GPL-3.0-or-later](LICENSE). Third-party components and data retain their respective licenses.
