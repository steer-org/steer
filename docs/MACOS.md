# macOS

Steer runs on Apple Silicon with macOS 13 or later. The app manages a packet tunnel through an Apple Network Extension. It includes sing-box, so you do not need to run a separate proxy service or install a command-line binary.

## Installation

For the stable channel:

```sh
brew tap steer-org/tap
brew install --cask steer-org/tap/steer
open -a Steer
```

Alternatively, extract `steer-macos-arm64.zip` from the [macOS release](https://github.com/steer-org/steer/releases/tag/v0.15.9) and move `Steer.app` into Applications. Launch it from that location.

1. Add a subscription or local file under **Sources**, or configure a node manually. Review [source formats and update behavior](SUBSCRIPTION_COMPATIBILITY.md).
2. Choose a route, a resolver and a default rule. Put any [domain exceptions](CONFIGURATION.md) above the default.
3. Save and apply. Start the first connection from Steer. Follow macOS prompts to approve the system extension and VPN configuration. If macOS requests a restart, return to Steer afterward.
4. Check the active exit and diagnostics. A working tunnel does not guarantee that a particular rule matches.

## Saving and connecting

| State | Where to look |
| --- | --- |
| Draft | Your current edits, including changes since the last save |
| Saved | The configuration on disk used for the next apply |
| Active | The configuration loaded by the running tunnel extension |

**Save** validates and writes the draft. **Apply Saved** uses the file on disk. **Save and Apply** does both. The connection switch operates on saved settings. Check the pending changes indicator before switching.

If another writer changes the saved file, Steer checks its revision before overwriting it. Review the changes and choose whether to reload or keep your local draft. Force-overwriting can discard the other writer’s changes.

During a live apply, Steer keeps the outer VPN session open. A changed runtime may restart the embedded sing-box instance and interrupt existing connections. If the replacement fails to start, Steer attempts to restore the previous instance. If that fails, it disconnects to release system routes.

## DNS and local networks

The extension supplies DNS and routing settings for the lifetime of the tunnel. Normal DNS queries entering the tunnel use the configured profiles. Apps can still choose their own encrypted DNS.

- Stable 0.15.9 uses direct DNS when no override applies. The 0.16 preview follows the traffic route by default. See [DNS precedence](CONFIGURATION.md#dns-routing).
- Private networks normally stay local. Explicit non-direct private destinations and [WireGuard AllowedIPs](WIREGUARD.md) can bring them into the tunnel. Some routing mode changes require a reconnect.
- The current extension leaves loopback, link-local and multicast networks to macOS and avoids selecting Continuity interfaces as the physical uplink. This matters for AirDrop, iPhone Mirroring and local discovery.

## Smart switching

Available in the **0.16 preview**. In the routing graph, pick an exit group and choose a fixed member, automatic testing for a node pool, or a named smart policy. A group can have up to eight policies. Only the active policy runs background probes.

For example, a group could contain a direct route and a WireGuard route to a private service. Choose direct when a local DNS probe returns the expected private address, and use the tunnel as the fallback elsewhere. Ensure the service and its resolver are both reachable over the selected path.

- Rule policies can check DNS answers, TCP reachability, HTTP responses or local subnets. Script policies use a sandboxed Starlark `select(ctx)` function.
- Switching to a policy, changing networks or waking the Mac can trigger reevaluation. Choosing a concrete member returns to fixed selection.
- These policies are local. Updating a subscription cannot supply a script. Review policy membership if the upstream group changes.

## VPN On Demand

The 0.16 preview can ask macOS when to start or stop the **whole tunnel**. Smart switching chooses an exit *inside* a tunnel.

Enable On Demand with at least one active rule. Select a network type and optional matching conditions such as Wi-Fi SSIDs, DNS servers or search domains. Choose connect, disconnect, leave unchanged, or evaluate a connection by domain. Review the options for sleep and quitting the app if the tunnel reconnects unexpectedly.

## Node region flags

In builds after 0.16.0-alpha.10, the overview and routing graph share a cache of node regions. Steer resolves node hostnames automatically for these labels. A flag reflects the registration data for an IP address and may differ from the server’s physical location.

## Updates and migration

The stable and preview casks share an app identity and settings. Back up the configuration before changing channels. Disconnect, remove system components through the app if required, then quit. To move from stable to preview:

```sh
brew uninstall --cask steer
brew install --cask steer-org/tap/steer@alpha
```

Use the app’s update check for stable builds. For the preview, disconnect and quit before running `brew update && brew upgrade --cask steer-org/tap/steer@alpha`. Before downgrading, remove the newer system extension through the app. An older build may reject newer settings.

Upgrading from the legacy LaunchDaemon build (0.15.8 or earlier)? On first launch with an empty App Group, an administrator can import the old configuration from `/Library/Application Support/Steer/config/config.json`. Check system components for the old service, then refresh your sources to recreate downloaded nodes. A non-administrator may need help accessing the old configuration.

## Troubleshooting

- **Cannot connect:** verify that macOS approved both the extension and VPN configuration. Start from the app before testing On Demand.
- **Unexpected exit:** check the first matching rule, current strategy and active member. In the preview, diagnostics accept a hostname or an IP address.
- **Missing changes:** compare the draft, saved and active configurations. A masked JSON preview may still contain private domains or addresses.
- **Logs:** the 0.16 preview keeps recent tunnel logs with a 24-hour retention window. Redact private network details before sharing.
- **Unsupported features:** the Mac adapter rejects source MAC rules, Linux kernel bypass options and Tor nodes.
