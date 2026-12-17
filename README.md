[![Watch the build](https://img.shields.io/badge/YouTube-Watch_the_build-FF0000?logo=youtube&logoColor=white)](https://youtu.be/DEUB627RTbk)

# RTL8821CU (rtw88) for OpenWrt 25.12

An OpenWrt recipe for the Realtek RTL8821CU USB Wi-Fi adapter (`0bda:c820`), so
it comes up on 2.4 GHz and 5 GHz on OpenWrt 25.12.6 x86/64 with kernel 6.12.112.

There is no driver source here and no patch: the adapter is driven by `rtw88`,
which is already in the kernel and which OpenWrt builds from the mac80211
backports package that ships with each release. What this repository saves you is
working out which packages and which firmware package you need, and a build
script that produces them for your exact kernel. It was tested on real hardware;
`docs/verified.md` has the evidence, command by command.

If you just bought the adapter and OpenWrt does not see it, start here.

## The adapter

| item | value |
|---|---|
| USB ID | `0bda:c820` |
| radio | RTL8821CU, 1x1 802.11ac, 2.4 + 5 GHz, USB 2.0 |
| modules | `rtw88_core`, `rtw88_usb`, `rtw88_8821c`, `rtw88_8821cu` |
| firmware | `/lib/firmware/rtw88/rtw8821c_fw.bin` |
| firmware package | `rtl8821ce-firmware` on 25.12 |
| driver | in-tree Linux `drivers/net/wireless/realtek/rtw88`, `GPL-2.0 OR BSD-3-Clause` |

Most "802.11ac 600 Mbps" USB dongles are this chip.

## Quick start

You need OpenWrt 25.12.x on x86/64 with kernel **6.12.112**. Check first:

```sh
uname -r                   # must print 6.12.112
cat /etc/openwrt_release   # TARGET should be x86/64
ls /usr/bin/apk            # 25.12 and newer use apk, not opkg
```

Try the official feed first. On a matching release you may not need anything from
this repository at all:

```sh
apk add kmod-rtw88-8821cu kmod-rtw88-usb kmod-rtw88-8821c kmod-rtw88
apk add rtl8821ce-firmware
reboot
```

Use the packages built here when your feed does not carry them, or when you want
a build pinned to your exact kernel. Copy them to `/tmp` on the router:

```sh
apk add --allow-untrusted /tmp/kmod-rtw88-*.apk
apk add --allow-untrusted /tmp/rtl8821ce-firmware-*.apk
reboot
```

On OpenWrt 24.10 and older the same recipe builds `.ipk` packages; install those
with `opkg install --force-depends`.

## Check it worked

```sh
lsusb | grep 0bda:c820
lsmod | grep rtw88
dmesg | grep -i rtw88
iw phy | grep -E '^Wiphy|Band [0-9]'
iw dev
```

You want a `Wiphy` with 2.4 and 5 GHz bands. On the build verified here `dmesg`
reports `Firmware version 24.11.0, H2C version 0` and
`loaded firmware rtw88/rtw8821c_fw.bin`.

## Bring it up as an access point

```sh
iw phy phy0 interface add wlan-ap type __ap
printf 'interface=wlan-ap\ndriver=nl80211\nssid=test-ap\nhw_mode=g\nchannel=6\n' > /tmp/ap.conf
hostapd -B /tmp/ap.conf && sleep 2 && iw dev
logread | grep -i 'AP-ENABLED'
```

Station, AP and monitor mode all work. For a permanent AP, configure
`/etc/config/wireless` and set a WPA2 or WPA3 key. Do not leave an open AP
running.

## Read this before you build

Three things cost hours on the first build here. None of them is this
repository's doing: two are properties of the official SDK, and one is what
happens when you build twice in the same tree.

**1. The SDK turns on `CONFIG_ALL` by itself.** An SDK's `Config.in` gives `ALL`
a default of `y`, so the first `make defconfig` writes `CONFIG_ALL=y`,
`CONFIG_ALL_KMODS=y` and `CONFIG_ALL_NONSHARED=y` into `.config` and selects
every package in the tree: 1,923 packages for 25.12.6, when you asked for four
kernel modules and a firmware blob. Deleting those three lines *after*
`defconfig` does not work - the next `make` regenerates the config and puts them
back. Write `# CONFIG_ALL is not set` into `.config` **before** the first
`defconfig`; `defconfig` keeps a value it finds and only fills in what is
missing. That takes the selection down to 1,314. `scripts/build.sh` does this.

**2. Six symlinks in the official SDK dangle.** The SDK this was built against is
the official one from `downloads.openwrt.org`: its sha256 matches the published
`sha256sums` and its usign signature verifies against the OpenWrt keyring. Inside
it, exactly six symlinks under `staging_dir/host/bin` point at the machine that
packaged the SDK:

| link | points at |
|---|---|
| `python`, `python3` | `/opt/venv/bin/python3.9` |
| `gcc` | `/builder/openwrt-25_12_x86_64/ccache_cc.sh` |
| `g++` | `/builder/openwrt-25_12_x86_64/ccache_cxx.sh` |
| `xxd` | `/builder/shared-workdir/build/scripts/xxdi.pl` |
| `ldconfig` | `/builder/shared-workdir/build/scripts/noop.sh` |

That is how OpenWrt packages the SDK. Nothing here added or patched them, and no
other entry in that directory is affected: the rest of the absolute paths there
(`/bin/bash`, `/bin/grep`, `/usr/bin/file`) are ordinary system paths that
resolve on any Linux. The first of the six to run is host `python3`, and the
build then dies in `wireless-regdb` - a dependency of `wifi-scripts`, which
`kmod-mac80211` needs - with:

```
staging_dir/host/bin/python3: No such file or directory
make[2]: *** [...wireless-regdb.../.built] Error 127
```

The error names `wireless-regdb`, but nothing is wrong with it.
`scripts/build.sh` repoints every dangling symlink under `staging_dir/host/bin`
at the local tool of the same name (`ldconfig` goes to the SDK's own
`scripts/noop.sh`) and says so in its output.

**3. Never run two builds in one tree.** Two concurrent `make` runs corrupt the
SDK's staging directory, and the failure surfaces in an unrelated package,
usually `libnl-tiny`. One build at a time per tree; use a second copy if you need
to build in parallel.

## Build it yourself

Use the SDK for the exact release you run: kernel modules are not portable
between kernels.

SDK downloads for every release and target:
<https://downloads.openwrt.org/releases/>. For 25.12.6 on x86/64:

```sh
wget https://downloads.openwrt.org/releases/25.12.6/targets/x86/64/openwrt-sdk-25.12.6-x86-64_gcc-14.3.0_musl.Linux-x86_64.tar.zst
sha256sum openwrt-sdk-25.12.6-*.tar.zst    # 1864152619092e781fa36a401960c8e9ae42d6a364c44ee5f0b197ca5f3c0fcc
mkdir -p /path/to/sdk
tar --zstd -xf openwrt-sdk-25.12.6-*.tar.zst -C /path/to/sdk --strip-components=1
SDK_DIR=/path/to/sdk ./scripts/build.sh
```

The script installs the SDK's base feed, repairs the six dangling symlinks, turns
`CONFIG_ALL` off, selects the four `kmod-rtw88*` symbols and
`rtl8821ce-firmware` in `.config`, builds the mac80211 package and copies the
resulting packages into `./out`. `docs/build.md` walks the same steps by hand,
including the ImageBuilder route and the 24.10 variant.

### How long the build takes

A clean build from a freshly extracted SDK, on a machine with **one core**,
took **17 minutes 20 seconds** (1,040 seconds). Most of that is the kernel and the mac80211
backports, which have to be built once per SDK tree; on a laptop or desktop with
more cores it is faster. A second run in the same tree only rebuilds the package
and takes a minute or two, because the script skips `defconfig` when `.config` is
already correct.

The same build was also recorded on video for a walkthrough. That session took
**25 minutes 41 seconds** on the same one-core machine, and the difference is the
recorder: rendering and encoding frames competed with the build for that single
core. The 17 minutes 20 seconds above is the clean measurement, with nothing else
running.

## If something does not work

| symptom | cause | fix |
|---|---|---|
| `apk` refuses the package | kernel mismatch | rebuild against your kernel (`uname -r`) |
| module loads, no `phy` | firmware missing | `ls /lib/firmware/rtw88/` |
| `rtw88_8821cu: probe failed` | USB autosuspend, or a hub that drops the device | try `usbcore.autosuspend=-1` |
| `Invalid module format` | version magic mismatch | rebuild for your kernel |
| 2.4 GHz only, no 5 GHz | regulatory domain | set `option country` in `/etc/config/wireless` |
| no interface but `Wiphy` present | the radio is up, nothing is configured | add an interface, or configure `/etc/config/wireless` |

More in `docs/troubleshooting.md`.

## What was verified on real hardware

| item | value |
|---|---|
| OpenWrt | 25.12.6 `r33311-981c978eff` |
| kernel | 6.12.112 |
| target | `x86/64`, generic, ext4-combined |
| toolchain | musl, gcc 14.3.0 |
| package format | `apk` v3 |
| built packages | `kmod-rtw88-8821cu-6.12.112.6.18.55-r2.apk`, 1,852 bytes; `rtl8821ce-firmware-20260221-r1.apk`, 57,721 bytes |

The adapter was passed through from the host to the router VM as a USB device:
firmware loaded, the radio scanned neighbouring networks, and `hostapd` reached
`AP-ENABLED` on 2.4 GHz and 5 GHz. `docs/verified.md` keeps the evidence.

## Compatibility

| must match | this build | how to check |
|---|---|---|
| package format | `apk` (25.12+) | `ls /usr/bin/apk /bin/opkg` |
| target | `x86/64` | `grep TARGET /etc/openwrt_release` |
| kernel | 6.12.112 | `uname -r` |
| release | 25.12.6 | `cat /etc/openwrt_release` |

Same release and kernel: install the packages directly. Different 25.12.x
kernel: rebuild with that SDK. 24.10 or older: rebuild, you get `.ipk`. Another
architecture: rebuild for that target.

## License and credits

Everything here is GPL-3.0 (see `LICENSE`). The firmware is not stored in this
repository: it is Realtek firmware under the vendor's own terms, and the
`rtl8821ce-firmware` package installs it. See `NOTICE`.

Nothing of the driver is stored here: `rtw88` is in-tree kernel code,
`GPL-2.0 OR BSD-3-Clause`, copyright Realtek Corporation, and OpenWrt builds it
from the mac80211 backports package. `THIRD_PARTY.md` lists every outside source,
one entry per source.

Not affiliated with Realtek or the OpenWrt project. Adapter names are used only to
say what works.
