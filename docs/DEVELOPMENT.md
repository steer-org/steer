# Development

Clone [steer-org/steer](https://github.com/steer-org/steer) and run these examples from the repository root. The [Go module](../go/go.mod) specifies the toolchain baseline. Use Node.js and Python 3 for UI and packaging checks. A Mac with Xcode is required for the app and extension.

## Build without installing

The Linux CLI, control daemon and router CLI are separate binaries. This example cross-compiles for x86_64. For a Linux ARM64 host use `GOARCH=arm64`. The published OpenWrt feed targets x86/64.

```sh
mkdir -p bin
(
  cd go
  export CGO_ENABLED=0 GOOS=linux GOARCH=amd64
  go build -trimpath -o ../bin/steer-linux-amd64 ./cmd/steer-linux
  go build -trimpath -o ../bin/steerd-linux-amd64 ./cmd/steerd
  go build -trimpath -o ../bin/steer-openwrt-amd64 ./cmd/steer-openwrt
)
```

A CLI binary alone does not install service units, a compatible sing-box, the Geo seed or the UI. See [Linux](LINUX.md) for the Qt build and [OpenWrt](OPENWRT.md) for router packages.

On macOS, build the Go bridge before running Swift tests. The unsigned app build is useful for compilation checks. It cannot establish a production VPN session.

```sh
./macos/scripts/build-ne-core.sh
(cd macos && swift test --disable-sandbox)
STEER_UNSIGNED_BUILD=1 ./macos/scripts/build-ne-app.sh
```

## Where a change belongs

- **Schema or semantics:** start in [intent](../go/internal/intent) and [compiler](../go/internal/compiler). Add negative cases and a fixture showing the emitted runtime settings. Update UCI decoding if the router supports the field.
- **Import or export:** keep source-specific conversion in [subscription](../go/internal/subscription). Test normalization, ownership, unsupported options, refreshes and round trips.
- **Networking:** keep TUN, nftables, routing and lifecycle decisions in the appropriate [platform adapter](../go/internal/platform). Exercise both failed activation and unchanged applies.
- **macOS:** [SteerApp](../macos/SteerApp) manages drafts, [SteerShared](../macos/SteerShared) provides bridge types and [SteerTunnel](../macos/SteerTunnel) runs the extension. See [architecture](ARCHITECTURE.md).
- **Local IPC:** review [daemon requests](../go/internal/daemon/server.go), peer authorization, revision checks and [Qt callers](../ui/qt/src) together.

## Shared UI definitions

Edit [uispec](../go/internal/uispec) and regenerate the checked-in contract. The generator writes the JSON specification plus the LuCI and Swift bindings. Review all outputs together.

```sh
(cd go && go run ./cmd/steer-ui-spec -root ..)
(cd go && go run ./cmd/steer-ui-spec -root .. -check)
python3 tests/check-ui-contract.py
python3 tests/check-luci-i18n.py
```

For local Mac developers, [install-local-dev.sh](../macos/scripts/install-local-dev.sh) can replace an installed build. Review its signing and installation behavior before use. For normal tests, use the non-installing commands above.

## Before submitting

Run the [test checklist](../tests/README.md). Keep fixtures free of passwords, private keys, live subscription URLs and personal network details. Include the target platform and version, the behavior you observed and how you verified the change.

## Release map

| Workflow | Output |
| --- | --- |
| [CI](../.github/workflows/ci.yml) | Core, package, interface and platform checks |
| [macOS](../.github/workflows/macos.yml) | Mac build and test jobs |
| [Geo data](../.github/workflows/geodata.yml) | SRS data and manifest for packaged seed files and updates |
| [Release](../.github/workflows/release.yml) | Tag verification, native builds, checksums, release assets and stable router feed |
| [Homebrew](../.github/workflows/homebrew.yml) | Isolated cask checks and publication |

Stable and alpha tags use separate Mac casks. A Mac-only release skips Linux, OpenWrt and feed publication. The [Linux archive script](../scripts/collect-linux-artifacts.sh) bundles the CLI, optional daemon, sysusers file, service units, example configuration, license and Geo data. The [OpenWrt repository script](../scripts/collect-openwrt-repository.sh) prepares the feed. See the maintainer notes on [packaging](PACKAGING.md) and [Mac distribution](../macos/DISTRIBUTION.md) in Chinese for signing and environment setup.
