# Troubleshooting

## At runtime

| symptom | what it means | what to do |
|---|---|---|
| `apk` refuses the package | the kernel version in the file name is not the running kernel | `uname -r`, rebuild against that kernel |
| module loads, no `phy` appears | firmware missing | `ls /lib/firmware/rtw88/`; install `rtl8821ce-firmware` |
| `rtw88_8821cu: probe failed` | USB autosuspend, or a hub that drops the device | try `usbcore.autosuspend=-1` |
| `Invalid module format` | version magic mismatch | rebuild against the running kernel |
| 2.4 GHz works, 5 GHz missing | regulatory domain | set `option country` in `/etc/config/wireless` |
| no interface but `Wiphy` present | the radio is up, nothing is configured | add an interface, or configure `/etc/config/wireless` |
| adapter not in `lsusb` at all | it is not on the bus | check the port, the cable and `dmesg` for a USB reset loop |

## While building

**The build compiles the whole distribution.** `CONFIG_ALL=y` was written into
`.config` by `make defconfig`, which selects every package in the tree. Delete the
three lines and the next `make` puts them back. Write
`# CONFIG_ALL is not set` into `.config` *before* `defconfig`, which is what
`scripts/build.sh` does; see `docs/build.md`.

**`wireless-regdb` fails with `No such file or directory` and `Error 127`.** The
SDK's `staging_dir/host/bin/python3` is a symlink to the machine that packaged the
SDK. Repoint the six dangling symlinks; `scripts/build.sh` does it, and
`docs/build.md` shows the loop.

**`No rule to make target 'package/kernel/mac80211/compile'`.** In an SDK the
feeds are installed under `package/feeds/base/`, so the path is
`package/feeds/base/mac80211/compile`. In a full source tree it is
`package/kernel/mac80211/compile`. `scripts/build.sh` picks whichever exists.

**Two `make` runs at once in one tree.** This corrupts the staging directory. The
symptom is an unrelated package failing to build, usually `libnl-tiny`. Never run
two builds in the same tree; use separate copies.

**ImageBuilder stops with a missing-image error.** A multi-line `PACKAGES=` value
breaks the quoting. Keep the list on one line.

## Checking a package before installing it

```sh
tar -tzf kmod-rtw88-8821cu-*.apk | head
```

The kernel version in the file name is the one the modules were compiled against.
If it is not your `uname -r`, do not install it.
