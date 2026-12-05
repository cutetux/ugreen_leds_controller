# DXP4800 GT: activity LEDs without the kernel module

Userspace LED monitor for the **UGREEN DXP4800 GT** (AMD Ryzen Embedded R2514)
running Proxmox VE 9 / Debian 13. It only uses the CLI from this repository,
so there is **no kernel module to build or sign**. That matters with
Secure Boot enabled: an unsigned `led-ugreen` DKMS module would need a
self-enrolled MOK key, this approach does not.

The LED MCU blinks and breathes on its own (`-blink`, `-breath`). The monitor
only polls `/proc/diskstats` and the NIC counters and sends an I2C command
when a state changes, so the bus sees a write only on transitions.

## What the LEDs show

| LED | Meaning |
|---|---|
| `disk1`..`disk4` | blink = I/O, steady = idle, dim = disk in standby, off = empty bay |
| disk colour | white = healthy, orange = reallocated sectors, red = SMART failed or pending/uncorrectable sectors |
| `netdev` | blink = traffic, steady = link, off = no link |
| netdev colour | white = 1G, cyan = 2.5G/5G, blue = 10G, orange = slower than 1G |
| `power` | steady white, breathing orange while the ZFS dataset `rpool/data` is still locked (encrypted, waiting for `zfs load-key`) |

Sleeping disks are never woken up: standby is checked with `hdparm -C`
(CHECK POWER MODE) and SMART health with `smartctl -n standby`. Health is
re-checked every 30 minutes and right after a disk wakes up.

## Findings on the DXP4800 GT

- The LED MCU sits at `0x3a` on one of the AMD buses (`SMBus PIIX4`), not on
  an Intel `I801` adapter, so the **v0.4-beta** CLI with its bus fallback is
  required.
- Writes need the **`smbus-block`** protocol. The default `legacy` protocol
  fails with `failed to change status!`. Set
  `UGREEN_LEDS_WRITE_PROTOCOL=smbus-block` (the scripts do).
- All LEDs are RGB.
- Bay N is SATA port N of the ASM1164 controller:
  `/dev/disk/by-path/pci-0000:01:00.0-ata-N`.

## Install

Build the CLI from `cli/` (v0.4-beta or later) and install it as
`/usr/local/bin/ugreen_leds_cli`. Then:

```bash
install -m 755 ugreen-ledmon ugreen-leds-static /usr/local/sbin/
install -m 644 ugreen-ledmon.service ugreen-leds-static.service /etc/systemd/system/
echo i2c-dev > /etc/modules-load.d/ugreen-leds.conf
modprobe i2c-dev
systemctl daemon-reload
systemctl enable --now ugreen-ledmon.service
```

`ugreen-leds-static` sets a calm static pattern. The monitor service runs it
on stop (`ExecStopPost`), so the panel never falls back to the rolling blink.

Requirements: `python3`, `hdparm`, `smartmontools`, `zfsutils-linux` (for the
lock indicator; without ZFS the power LED just stays white).

## Configuration

Colours, brightness, blink timing, poll interval and the bay mapping are
constants at the top of `ugreen-ledmon`. After changes:
`systemctl restart ugreen-ledmon`.
