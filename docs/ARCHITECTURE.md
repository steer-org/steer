# Architecture

Steer coordinates configuration and lifecycle. [sing-box](https://github.com/SagerNet/sing-box) forwards traffic. Each platform supplies the interface, DNS integration, service management and runtime constraints it needs.

## From a rule to a connection

```text
OpenWrt UCI    Linux JSON    macOS app
      \            |            /
       +----- saved configuration
                    + downloaded node store
                    |
             canonical intent
                    |
        validation and compilation
                    |
       sing-box config + platform plan
                    |
          prepare → activate → check → finalize
```

Take the [example domain rule](CONFIGURATION.md#route-one-domain-through-a-proxy). Its references identify a DNS profile and an exit. Changing the server behind that exit leaves the rule intact. On the current branch the resolver normally follows the traffic route. A profile can specify another query route, and a local DNS group can override that decision for a particular profile and exit.

## Data ownership

| Area | Responsibility |
| --- | --- |
| [Intent](../go/internal/intent) | Schema, strict JSON decoding, IDs, references, selector membership and validation errors |
| [Subscription](../go/internal/subscription) | Source parsing, policy conversion, node identity, per-source storage and migration |
| [Platform validation](../go/internal/validation) | Listener reservations, platform support and installed Geo categories |
| [Compiler](../go/internal/compiler) | Turn intent and platform options into sing-box settings and stable digests |
| [Generation](../go/internal/generation) | Candidate files, publication and runtime equivalence checks |
| [Apply](../go/internal/apply) | Coordinate a backend’s prepare, activate, health and finalize operations |
| [Probes](../go/internal/probe) and [telemetry](../go/internal/telemetry) | Target measurements and runtime observations |
| [Smart switching](../go/internal/smartswitch) | Evaluate active local policies on macOS |
| [UI specification](../go/internal/uispec) | Shared field and capability definitions |

An ordinary configuration file contains manual nodes. Subscription nodes are joined before validation. The compiler consumes that resolved input, not a live subscription URL. A refresh can therefore change the effective configuration without changing the original manual node list.

## Applying changes

1. The caller decodes, attaches sources and validates. The backend checks platform-specific constraints. A disabled intent takes the disable path.
2. **Prepare** creates a candidate. This is where runtime checks such as native configuration support and available Geo files matter.
3. **Activate** publishes the candidate. The Linux and OpenWrt adapters compare runtime files and check health to avoid an unnecessary service restart.
4. **Check** verifies the activated runtime. **Finalize** completes the transition. The apply result records whether activation, restart or rollback occurred.

The [shared apply coordinator](../go/internal/apply/apply.go) attempts rollback on a health failure or an activation error that reports a restart, when the backend supports rollback. Recovery requires a usable previous generation and can itself fail. On first install there may be nothing to restore. A failed apply does not automatically undo edits to the saved configuration.

On macOS, the app and packet tunnel negotiate the change separately. The app stages a candidate and the extension prepares its copy of the runtime. A changed core can interrupt existing connections even when the outer tunnel remains up. See [Mac lifecycle](MACOS.md#saving-and-connecting).

## Platform boundaries

### OpenWrt

[LuCI](../luci-app-steer) uses RPC and UCI. The [router CLI](../go/cmd/steer-openwrt) and [adapter](../go/internal/platform/openwrt) manage procd, sing-box TUN and nftables. The package installs a scheduled subscription check. The interface and firewall rules belong to the active generation.

### Linux

The [CLI](../go/cmd/steer-linux) applies canonical JSON through the [Linux adapter](../go/internal/platform/linux). `steer.service` starts the data plane. The optional [steerd](../go/cmd/steerd) daemon exposes a local, peer-authorized Unix socket used by the [Qt client](../ui/qt). Its request schema version is separate from the routing configuration schema. Writes can fail with `REVISION_CONFLICT` if the saved file changed.

Linux and OpenWrt both use sing-box for ordinary TUN DNS handling and add nftables handling for local destinations. Linux handles local output as well as forwarded packets. Inspect the [nftables renderer](../go/internal/nftables) when debugging a difference between host and container traffic.

### macOS

[SteerApp](../macos/SteerApp) edits the saved configuration via [SteerShared](../macos/SteerShared) and the [Go bridge](../go/cmd/steer-ne). The [packet tunnel](../macos/SteerTunnel) owns the Network Extension interface and runs the [embedded core](../go/internal/necore). App Group storage separates saved configuration, subscription state and runtime generations. The app does not need the Linux control daemon.

## Design history

The [subscription store decision](adr/0003-subscription-node-store.md) and [Network Extension decision](adr/0004-macos-ne-packet-tunnel.md) explain the migrations. The [older LaunchDaemon design](adr/0002-macos-launchd-tun.md) documents the pre-0.15.9 Mac runtime.

[Platform support](SCOPE.md) · [Development](DEVELOPMENT.md)
