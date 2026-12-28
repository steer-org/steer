# Testing Steer

Run commands from the repository root unless specified. The [CI workflow](../.github/workflows/ci.yml) contains the complete build matrix. Use the [development guide](../docs/DEVELOPMENT.md) for prerequisites.

## Fast feedback

Run the core tests for configuration, compilation, updates, switching and the CLI. They do not install a service.

```sh
(
  cd go
  go test ./internal/intent ./internal/compiler ./internal/apply ./internal/subscription ./internal/smartswitch ./cmd/steer-linux ./cmd/steer-openwrt
)
```

For a full Go pass with a race-enabled toolchain:

```sh
(cd go && go test -race ./... && go vet ./...)
```

Check shared interface contracts, LuCI behavior and release pins:

```sh
python3 tests/check-luci-i18n.py
python3 tests/check-release-consistency.py
python3 tests/check-ui-contract.py
node tests/node/luci_view_test.js
node tests/node/steer_helper_test.js
```

## Validate sample configurations offline

Build both command packages for your **host**. Running `validate` on these fixtures does not apply the configuration or change the network. The samples do not require a Geo seed or a running sing-box.

```sh
mkdir -p bin
(cd go && go build -o ../bin/check-linux ./cmd/steer-linux)
(cd go && go build -o ../bin/check-openwrt ./cmd/steer-openwrt)
./bin/check-linux validate --config linux/config.example.json --state-dir tests/fixtures
./bin/check-openwrt validate --config steer/files/etc/config/steer --node-dir tests/fixtures
```

Expect `"ok": true` and no errors. Repeat with copies containing the [domain example](../docs/CONFIGURATION.md). Move the enabled domain rule after the default to check that validation reports `RULE_AFTER_DEFAULT`. Tests using Geo categories need a matching manifest and seed.

## Runtime integration

**Only use disposable environments for these tests.** They can change services, firewall rules, routes, namespaces and files in system directories. The router harness removes the test binary during cleanup.

| Test | Environment and checks |
| --- | --- |
| [OpenWrt VM](integration/run-openwrt-vm.sh) | Dedicated x86/64 VM with root access. Review `STEER_BIN` and `SING_BOX_BIN`. Exercises UCI, procd, TUN, firewall and cleanup. |
| [Linux systemd](integration/run-linux-system.sh) | Use the [image](integration/linux-system.Dockerfile) and [container launcher](integration/start-linux-system-container.sh) with CI’s matching artifacts. The test requires a disposable root container and `STEER_LINUX_SYSTEM_TEST=1`. |
| [Native DNS](integration/check-native-dns.py) | Use the generated Linux or router fixtures. Test DNS packets to local and remote destinations separately. |
| [Netlink guard](integration/check-netlink-guard.py) | Test recovery after changes to managed network resources in the isolated CI environment. |
| [ICMP](integration/check-icmp.py) | Exercise routing decisions independently of TCP and DNS. |
| [WireGuard](../docs/WIREGUARD.md#troubleshooting-and-privacy) | Optional userspace endpoint test with a compatible sing-box binary. |

## macOS

Build the static core once before invoking the Swift tests. Rebuild after changes to Go or the bridge.

```sh
./macos/scripts/build-ne-core.sh
(cd macos && swift test --disable-sandbox)
python3 tests/check-macos-packaging.py
python3 tests/check-macos-distribution.py
```

For a signed build on a test Mac:

1. On a clean profile, confirm first-connect authorization, rejected authorization and retry. Test migration from an old configuration separately.
2. Save a draft while disconnected. Apply and verify the active generation. Test unsaved changes, revision conflicts and a failed native check.
3. Compare unchanged and changed applies. Confirm recovery after a failed replacement and verify that disconnect restores the system’s routing and DNS.
4. Exercise private destinations, captive portal access, AirDrop, iPhone Mirroring and a Wi-Fi change. Check IPv4 and IPv6 separately.
5. On preview builds, check On Demand actions, manual exit selection, smart policy fallback, inactive policies, sleep/wake and logs.
6. Recheck subscription refresh while connected and disconnected. Confirm that disabling a rule source and deleting it have the intended different effects.

Never publish raw tunnel logs, configuration files or test output containing credentials.
