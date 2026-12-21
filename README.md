# OpenWrt build: B-OptiX BO-RT622-G31-G2

## Important source selection

The `master` branch of `102gto102-cpu/openwrt` currently does **not** contain the
BO-RT622-G31-G2 device profile. The profile exists in the development branch
`akosmakov/openwrt:feature/snr-advance-ax2_and_bo-rt622-g31-g2` associated with
OpenWrt PR #24726. The workflow therefore checks out that branch rather than
silently attempting to build an unsupported target from the mirror's master.

This is a development port. A successful compile does not prove that flashing
is safe on every hardware batch. Do not flash until the board identity, recovery
method, and image type have been confirmed for your actual unit.

## Configuration

- Device: `bo_rt622-g31-g2`
- Target: `mediatek/filogic`
- LuCI: enabled
- LuCI language: Russian base translation enabled
- VPN clients: none
- Requested packages: ca-bundle, kmod-nft-tproxy, kmod-nft-fib,
  kmod-nf-conntrack-netlink, kmod-tun

`kmod-tun` is retained because it was in your requested package list; it is
not itself a VPN client. No WireGuard or AmneziaWG client is selected.

## Install into your GitHub repository

1. Download and unpack this archive.
2. Copy `.config` into the root of your GitHub repository.
3. Copy `.github/workflows/build.yml` into the same path in your repository.
4. Commit and push.
5. Open **Actions** → **Build OpenWrt - BO-RT622-G31-G2** → **Run workflow**.
6. When the run finishes, download the `openwrt-bo-rt622-g31-g2` artifact.

The workflow builds on GitHub-hosted Ubuntu and stores the firmware as an
Actions artifact for 14 days.

## Notes

- The workflow uses `make defconfig` to resolve dependencies and normalize
  the configuration.
- Kernel modules must match the exact kernel built into this image. Do not
  install kmods from another OpenWrt build.
- The resulting factory image and sysupgrade image have different purposes.
  Do not assume either is suitable for the stock EasyWRT web updater.
- Keep a verified stock firmware and a tested recovery route before flashing.
