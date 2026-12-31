# Linux

[Steer](../README.md) runs as a systemd service on x86_64 and aarch64. It can route local traffic and forwarded traffic from VMs and containers. You can operate it entirely through the CLI. The optional desktop client uses a Unix socket.

## Install from a release

Choose [stable Linux packages](https://github.com/steer-org/steer/releases/tag/v0.16.0) or another [release with Linux assets](SCOPE.md#release-channels). Install sing-box, iproute2, nftables, CA certificates, tar and zstd. The host needs a working TUN device. Check that sing-box is available at `/usr/bin/sing-box` and nft at `/usr/sbin/nft`.

Download the archive for your CPU and `SHA256SUMS` from the **same release** into a clean directory. For x86_64, run the following in order, stopping on any error. Replace `x86_64` with `aarch64` on ARM64.

```sh
sha256sum --ignore-missing -c SHA256SUMS
```

Check that the archive itself was listed as `OK` before extracting it.

```sh
tar --zstd -xf steer-linux-x86_64.tar.zst
cd steer-linux-x86_64
```

The following commands install the CLI, Geo seed and units. They keep an existing configuration.

```sh
sudo install -m 755 steer /usr/bin/steer
sudo install -d -m 700 /etc/steer /var/lib/steer
if ! sudo test -e /etc/steer/config.json; then
  sudo install -m 600 config.example.json /etc/steer/config.json
fi
sudo install -d -m 755 /usr/share/steer/geodata-seed
sudo cp -a geodata-seed/. /usr/share/steer/geodata-seed/
sudo install -m 644 systemd/steer.service systemd/steer-subscription.* /etc/systemd/system/
sudo systemctl daemon-reload
sudo steer validate
```

## First connection

The [example](../linux/config.example.json) starts disabled. Keep a local console available if changing a remote host. Review the resolver, bootstrap address and all three HTTPS probe URLs. To test the direct route, set `main.enabled` to `true` and keep the default rule. To add a proxy first, follow the [domain example](CONFIGURATION.md#route-one-domain-through-a-proxy).

```sh
sudoedit /etc/steer/config.json
sudo steer validate && sudo steer apply
sudo steer status
sudo steer health
```

When the configuration works, enable startup at boot with `sudo systemctl enable steer.service`. For scheduled subscription checks, also run `sudo systemctl enable --now steer-subscription.timer`. The timer starts five minutes after boot and then runs every 15 minutes. Each source has its own update interval.

To turn routing off, set `main.enabled` to `false` and apply. To keep the unit from starting at boot, run `sudo systemctl disable --now steer.service`. The stop hook runs cleanup.

## Optional desktop client

The archive ships the `steerd` control daemon and its service unit. Install these from the extracted directory if you need a local client. There is no HTTP login or web token.

```sh
sudo install -m 755 steerd /usr/bin/steerd
sudo install -Dm644 sysusers.d/steer.conf /usr/lib/sysusers.d/steer.conf
sudo systemd-sysusers /usr/lib/sysusers.d/steer.conf
sudo install -m 644 systemd/steerd.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now steerd.service
```

The service uses `/run/steer/steer.sock`. Only grant membership in the `steer` group to trusted local administrators. Clients can change system routing and access configuration data. Group membership changes require a fresh login.

Build the [Qt client](../ui/qt) from the matching source checkout. Use CMake 3.21+, a C++20 compiler and Qt 6 Widgets and Network. Run these commands from the repository root.

```sh
cmake -S ui/qt -B build/qt
cmake --build build/qt
./build/qt/steer-qt
```

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Validation passes but activation fails | Inspect `sudo journalctl -u steer.service -b -n 80` for sing-box compatibility, TUN, or nft errors. |
| Desktop cannot connect | Check `systemctl status steerd.service`, `id` and the socket permissions. The routing unit and control daemon are separate services. |
| DNS works on the host but fails in a container | Inspect the container resolver, the forwarding path and local DNS listeners on ports 1053 (IPv4) and 1054 (IPv6). |
| Subscription data appears stale | Check `sudo steer subscription status` and `journalctl -u steer-subscription.service`. Compare saved and active state before reapplying. |

## Runtime files

- `/etc/steer/config.json` holds your editable configuration. Keep it private.
- `/var/lib/steer/subscription-nodes/` holds downloaded nodes. `/var/lib/steer/subscriptions/` stores refresh status.
- `/run/steer/current` identifies the active generation. `/run/steer/last-apply.json` records the most recent apply attempt.
- `/usr/share/steer/geodata-seed/` contains the shipped Geo files and manifest.

The service is part of `nftables.service` for restart purposes. Restarting nftables can restart Steer and interrupt active connections.
