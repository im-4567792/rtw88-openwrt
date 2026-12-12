# Building the rtw88 packages

Two routes. The SDK route builds packages you install afterwards; the
ImageBuilder route bakes them into a firmware image. Both need the release to
match the kernel you run.

Nothing of the driver is built from source here: the four `kmod-rtw88*` packages
and `rtl8821ce-firmware` are built by OpenWrt from the mac80211 backports package
that ships with the release. This repository selects them, builds them for your
kernel, and hands you the files.

## Which release and kernel

| OpenWrt | kernel | package format | notes |
|---|---|---|---|
| 25.12.x (current stable) | 6.12.x | `apk` | what this repository was built and tested against |
| 24.10.x | 6.6.x | `ipk` | same recipe, different output |

Kernel modules are tied to the exact kernel version, not just the release. The
kernel version is part of the package file name for that reason.

## SDK route

1. Download the SDK for your release and target. All releases and targets:
   <https://downloads.openwrt.org/releases/>. For 25.12.6 on x86/64:

```sh
wget https://downloads.openwrt.org/releases/25.12.6/targets/x86/64/openwrt-sdk-25.12.6-x86-64_gcc-14.3.0_musl.Linux-x86_64.tar.zst
sha256sum openwrt-sdk-25.12.6-*.tar.zst    # 1864152619092e781fa36a401960c8e9ae42d6a364c44ee5f0b197ca5f3c0fcc
mkdir -p /path/to/sdk
tar --zstd -xf openwrt-sdk-25.12.6-*.tar.zst -C /path/to/sdk --strip-components=1
```

2. Install the SDK's feeds. A fresh SDK ships them uninstalled: its `package/`
   directory holds only the base tree, so the mac80211 package that carries the
   rtw88 modules does not exist yet. `scripts/build.sh` does this for you; by
   hand:

```sh
cd /path/to/sdk
./scripts/feeds update base
./scripts/feeds install -a
```

3. Build from the top of this repository:

```sh
SDK_DIR=/path/to/sdk ./scripts/build.sh
```

4. Collect the packages from `./out`.

`scripts/build.sh` installs the base feed, repairs the six dangling symlinks in
the SDK, turns `CONFIG_ALL` off, selects the four `kmod-rtw88*` symbols and
`rtl8821ce-firmware`, builds the mac80211 package and copies the results into
`./out`.

### CONFIG_ALL, or why the build seems to build everything

An SDK's `Config.in` gives `ALL` a default of `y`, so the first `make defconfig`
writes `CONFIG_ALL=y`, `CONFIG_ALL_KMODS=y` and `CONFIG_ALL_NONSHARED=y` into
`.config` and selects every package in the tree - 1,923 of them on 25.12.6. The
script writes `# CONFIG_ALL is not set` into `.config` before the first
`defconfig`, which `defconfig` keeps; that brings the selection to 1,314.
Deleting the three lines after `defconfig` does not work: the next `make`
regenerates the config and puts them back.

### Six dangling symlinks in the SDK

The SDK this repository is built and tested against is the official one from
`downloads.openwrt.org`. Its sha256 matches the published `sha256sums`, and its
usign signature verifies against the OpenWrt keyring, so the tarball is the one
OpenWrt published.

That tarball contains exactly six symlinks under `staging_dir/host/bin` that point
at the machine that packaged it and resolve nowhere else:

| link | points at |
|---|---|
| `python`, `python3` | `/opt/venv/bin/python3.9` |
| `gcc` | `/builder/openwrt-25_12_x86_64/ccache_cc.sh` |
| `g++` | `/builder/openwrt-25_12_x86_64/ccache_cxx.sh` |
| `xxd` | `/builder/shared-workdir/build/scripts/xxdi.pl` |
| `ldconfig` | `/builder/shared-workdir/build/scripts/noop.sh` |

That is how OpenWrt packages the SDK. Nothing in this repository added or patched
them, and no other entry in that directory is affected: the rest of the absolute
paths there (`/bin/bash`, `/bin/grep`, `/usr/bin/file`) are ordinary system paths
that resolve on any Linux.

The first of the six to be run is host `python3`, and the build stops in
`wireless-regdb` - a dependency of `wifi-scripts`, which `kmod-mac80211` needs -
with:

```
staging_dir/host/bin/python3: No such file or directory
make[2]: *** [...wireless-regdb.../.built] Error 127
```

The error names `wireless-regdb`, but nothing is wrong with it. `scripts/build.sh`
repoints every dangling symlink under `staging_dir/host/bin` at the local tool of
the same name (`ldconfig` goes to the SDK's own `scripts/noop.sh`). By hand:

```sh
for l in /path/to/sdk/staging_dir/host/bin/*; do
	[ -L "$l" ] && [ ! -e "$l" ] || continue
	n="${l##*/}"
	case "$n" in
		python|python3) t="$(command -v python3)" ;;
		ldconfig)       t="/path/to/sdk/scripts/noop.sh" ;;
		*)              t="$(command -v "$n")" ;;
	esac
	[ -n "$t" ] && [ -e "$t" ] && ln -sfn "$t" "$l"
done
```

### Selecting the packages by hand

If you would rather drive `make menuconfig`, install the feeds first as in step 2,
then select:

```
CONFIG_PACKAGE_kmod-rtw88=m
CONFIG_PACKAGE_kmod-rtw88-usb=m
CONFIG_PACKAGE_kmod-rtw88-8821c=m
CONFIG_PACKAGE_kmod-rtw88-8821cu=m
CONFIG_PACKAGE_rtl8821ce-firmware=y
```

Then build. The path depends on the tree: an SDK installs the feed under
`package/feeds/base/`, a full source tree keeps it at `package/kernel/mac80211`.

```sh
make -C /path/to/sdk package/feeds/base/mac80211/compile V=s      # SDK
make -C /path/to/tree package/kernel/mac80211/compile V=s         # source tree
```

Asking for a package that is not in the tree gives `No rule to make target`, which
is what the wrong path looks like.

## ImageBuilder route

Use this when you want a router image that already contains the drivers.

1. Download the ImageBuilder for your release and target from
   <https://downloads.openwrt.org/releases/>.
2. Run
   `make image PROFILE=... PACKAGES="kmod-rtw88-8821cu kmod-rtw88-usb kmod-rtw88-8821c kmod-rtw88 rtl8821ce-firmware ..."`.

Keep the `PACKAGES` list on one line. A multi-line value breaks the quoting and
the build stops with a missing-image error.

## Building for OpenWrt 24.10

Same steps, the 24.10 SDK, and the output is `.ipk` instead of `.apk`. No source
change is needed. Install with:

```sh
opkg install --force-depends kmod-rtw88-8821cu_*.ipk
```

## Reproducing this exact build

```sh
make -C /path/to/sdk package/feeds/base/mac80211/compile V=s -j"$(nproc)"
```

Never twice at the same time in one tree. Two concurrent `make` runs corrupt the
staging directory, and the failure surfaces in an unrelated package.
