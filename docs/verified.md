# What was verified, and how

Everything below was observed on real hardware, on OpenWrt 25.12.6
(`r33311-981c978eff`), kernel 6.12.112, target x86/64 generic ext4-combined,
musl, gcc 14.3.0. The router was a VM on a hypervisor with the adapter passed
through to it, which is the same path a bare-metal install takes once the device
is on the bus.

## The adapter

| item | value |
|---|---|
| model | Realtek RTL8821CU |
| USB ID | `0bda:c820` |
| modules | `rtw88_core`, `rtw88_usb`, `rtw88_8821c`, `rtw88_8821cu` |
| radio | 2.4 + 5 GHz, 802.11ac 1x1 |
| built packages | `kmod-rtw88-8821cu-6.12.112.6.18.55-r2.apk`, 1,852 bytes; `rtl8821ce-firmware-20260221-r1.apk`, 57,721 bytes |

## Enumeration

```sh
lsusb
```

The adapter appeared as `0bda:c820`.

## Driver load and firmware

```sh
lsmod | grep rtw88
dmesg | grep -i rtw88
```

`rtw88_8821cu` loaded, reported `Firmware version 24.11.0, H2C version 0`, and
`loaded firmware rtw88/rtw8821c_fw.bin`.

## Radio and scan

```sh
iw phy | grep -E '^Wiphy|Band [0-9]'
iw dev wlan0 scan | grep -E 'SSID|signal'
```

One Wiphy with a 2.4 GHz and a 5 GHz band, and neighbouring networks visible with
signal levels.

## Access point mode

```sh
iw phy phy0 interface add wlan-ap type __ap
hostapd -B /tmp/ap.conf
logread | grep -i 'AP-ENABLED'
```

`hostapd` reached `AP-ENABLED` on 2.4 GHz and on 5 GHz, and a client associated
and passed traffic.

## Default state after install

The wireless configuration ships with the radio disabled. Nothing turns an open
access point on by itself: enabling a radio is a deliberate step, and it should be
done with a WPA2 or WPA3 key.

## What is not claimed

* No long-term soak test. The verification is functional: load, scan, associate,
  serve as an AP.
* No throughput benchmark is published here, because it depends on the host, the
  USB controller and the channel, not on the driver package.
* Only x86/64 was built here. The recipe is target-independent, but an ARM or
  MIPS build has not been run in this repository.
