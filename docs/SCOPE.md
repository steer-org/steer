# Platform support and release channels

[Steer](../README.md) uses the same configuration model on three platforms. Each installation controls its own network stack. On a router, this can include traffic from other devices that use it as their gateway.

## Release channels

Choose a build by platform. Use the files attached to the matching release and keep a backup of your configuration before switching channels.

| Build | What to expect |
| --- | --- |
| [v0.16.0](https://github.com/steer-org/steer/releases/tag/v0.16.0) | Current stable release for OpenWrt, Linux and macOS. DNS follows the traffic route by default on all platforms. The Mac build embeds sing-box in a Network Extension and includes smart switching, VPN On Demand and shared node region flags. Available through the [stable cask](https://github.com/steer-org/homebrew-tap/blob/HEAD/Casks/steer.rb). |
| [v0.15.9](https://github.com/steer-org/steer/releases/tag/v0.15.9) | Earlier macOS-only stable release (Network Extension with direct DNS fallback by default). |
| [v0.15.8](https://github.com/steer-org/steer/releases/tag/v0.15.8) | Earlier stable Linux archives and OpenWrt packages. The Mac DMG uses the legacy LaunchDaemon design. |
| [Default branch](https://github.com/steer-org/steer) | Development source. Preview builds, when published, ship via the [preview cask](https://github.com/steer-org/homebrew-tap/blob/HEAD/Casks/steer@alpha.rb). |

A shared schema number does **not** guarantee feature parity. For example, v0.15.8 and v0.16.0 both use schema 10, but the older parser predates remote rule sets and selector routes. Export or back up the original before opening it in a newer build. For older binaries, check the release tag's field definitions.

## Platform matrix

This table describes the default branch. See [configuration](CONFIGURATION.md) for rule semantics.

| Capability | [OpenWrt](OPENWRT.md) | [Linux](LINUX.md) | [macOS](MACOS.md) |
| --- | --- | --- | --- |
| Primary interface | LuCI and CLI | CLI, optional Qt client | App and menu bar |
| Saved settings | UCI | JSON | App Group JSON |
| Runtime | procd, external sing-box | systemd, external sing-box | Packet tunnel, embedded sing-box |
| Local network policy | TUN and nftables | TUN and nftables | Network Extension routes and DNS |
| Match source MAC | Yes, if visible | Yes, if visible | No |
| Managed WireGuard tunnels | No | No | Yes |
| Probe and Starlark smart switching | No | No | Yes |
| VPN On Demand | No | No | Yes |

## Boundaries

- A route can select an existing proxy. Steer does not supply proxy accounts.
- Source addresses and MACs depend on where Steer sees the traffic. A routed or translated client may no longer be individually identifiable.
- An application using its own encrypted DNS can bypass the configured resolver. A successful probe only tests the selected target.
- Platform capabilities and installed sing-box build options affect which configurations can run. Validate locally and check runtime health after applying.
- There is no general-purpose command for restoring arbitrary configuration history. Save independent backups before changing a remote network.
