# Third-party sources

Everything in this repository comes from one of three places, and each entry
below says which:

* **Upstream** - build input or in-tree kernel code, not stored here.
* **Third-party** - someone else's published material, included here.
* **This repository** - written here.

## rtw88 driver sources

* State: **Upstream**, not redistributed here
* Source: the Linux kernel `drivers/net/wireless/realtek/rtw88`, as shipped in
  the OpenWrt mac80211 backports package, backports 6.18.55 in OpenWrt 25.12.6
* License: `GPL-2.0 OR BSD-3-Clause`, copyright Realtek Corporation

The adapter is driven by this in-tree code. No driver source is stored or patched
in this repository; the build script only selects the kernel module packages that
OpenWrt already builds from it.

## Realtek firmware

* State: **Third-party**, not stored here
* File at runtime: `/lib/firmware/rtw88/rtw8821c_fw.bin`
* Origin: Realtek firmware, redistributed by the Linux firmware project and
  installed on OpenWrt by the `rtl8821ce-firmware` package, which
  `scripts/build.sh` builds for your kernel
* Terms: the vendor's own redistribution terms, not the GPL

## OpenWrt SDK and toolchain

* State: **Upstream**, build input only
* Source: <https://downloads.openwrt.org/releases/>
* Not redistributed here. The CI downloads the SDK for the target release and
  checks its sha256.

## License text

* State: **Third-party**
* `LICENSE` - GNU General Public License version 3, Free Software Foundation
