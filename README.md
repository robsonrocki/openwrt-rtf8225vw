# OpenWrt port research — Askey RTF8225VW ("Vivo Box" Fibra Wi-Fi 6)

Community research toward running **OpenWrt** on the **Askey RTF8225VW** GPON ONT
(Airoha/EcoNet **EN7529**, die **EN7523**), shipped by Vivo (Telefónica Brasil) with
locked operator firmware.

**Goal (improvement for owners):** give RTF8225VW owners a documented path to
**root access, a full backup, and eventually OpenWrt** — so you control your own
hardware (your SSIDs/passwords, no forced operator management, persistent config).
Until now there was **no public dump or root method** for this exact model
(the only thread on it was *requesting* one).

> **Status: research / work-in-progress.** Hardware fully characterized, root + backup
> working, secure-boot identified, board DTS drafted. **GPON/boot bring-up needs UART** —
> see [Secure boot](#secure-boot--the-blocker) and [Next steps](#next-steps).
>
> ⚠️ Nothing here is signed/endorsed by Askey or Vivo. Flashing a GPON ONT can brick it
> and can break your fibre service. Do this only on your own device, with a backup
> internet connection, and read [the brick warning](#brick-warning) first.

---

## Hardware (measured on real units)

| Block | Detail |
|---|---|
| **SoC** | Airoha/EcoNet **EN7529** (die EN7523), ARMv7 2× Cortex-A53, board id `en7523_evb` |
| **RAM / Flash** | 512 MB DDR3 · **256 MB SPI-NAND** (erase 0x20000) |
| **Wi-Fi** | **MT7915 ×2** (PCI `14c3:7915`, 2.4 + 5 GHz Wi-Fi 6 DBDC) → `mt76` |
| **Ethernet** | Airoha eth + internal MT7530-compat switch, **4× GbE LAN** (no 2.5G) |
| **GPON** | `en7526g` MAC, netdevs gpon0/veip0/**omci**, onu_type=2 · BOSA: MENTECH MB374 class, LD/TIA MACOM, APD OPTO SENSOR |
| **VoIP** | 2× FXS (optional) |
| **Boot** | zloader/tcboot (U-Boot 2014.04 + ECNT), console ttyS0 115200n8, A/B dual image |
| **Stock kernel** | Linux 4.4.115 (no `CONFIG_KEXEC`) |

## Root access (no UART, no soldering)

The SSH `support` account (password on the device label) drops into a **restricted
`aspsh`** shell that runs **as root** (uid 0) but blocks `sh`. `aspsh` builds the command
string and calls `system()`, checking only the **first word** → classic command injection:

```sh
# at the aspsh ' > ' prompt (ssh support@192.168.15.1):
cat /dev/null; id          # -> uid=0(support) gid=0(root)
cat /dev/null; sh           # -> interactive root shell
```

`/etc/passwd` shows `support` and `admin` are both **uid 0**, shells `/bin/aspsh`,
MD5-crypt with **empty salt** (`$1$$...`). `/` is squashfs **ro**; `/etc` is tmpfs rw.
All tools present: `nanddump dd mtd_debug flashcp flash_erase tftp scp telnetd dropbear`.

> This is the piece the community was missing — root on the stock firmware, no hardware mod.

## Backup / dump (over the network)

`aspsh`'s `cat` runs as root, so it can read raw MTD devices:

```sh
cat /dev/null; nanddump -q /dev/mtd14   # stream a partition out over ssh
```

See [`docs/flash-map.md`](docs/flash-map.md) for the **measured** partition layout
(offsets read from `/sys/class/mtd/*/offset`, not guessed — there is a BMT gap before
`reservearea`, so computing offsets is wrong).

## Secure boot — the blocker

The bootloader (`mtd0`, zloader/tcboot) **verifies image signatures**. Strings in the dump:

```
Code Signing · id-ecPublicKey · id-kp-codeSigning
RSA SHA-224/256/384/512 · RSASSA-PSS · rsa.E/rsa.N
SECURE_AERA · SECURE_VAILD · SECURE_INVAILD · secure_data overflow
build: V7_3_267_800_verify_...
```

→ An **unsigned OpenWrt image is rejected** (`SECURE_INVAILD`). Recovery prompt is
**`Press x to update firmware`** over UART (`uboot_filename=tcboot.bin`); no automatic
network recovery. `CONFIG_KEXEC` is **off**, so you cannot RAM-boot a kernel from Linux either.

**Consequence:** the realistic path (as on sibling EN7523 boards) is to **replace the
stock loader with OpenWrt U-Boot via UART** (`loady` into RAM, test, then flash slot B) —
see the base ports below. There is **no safe network-only flash** on this device.

## Port files

- [`dts/en7523-askey-rtf8225vw.dts`](dts/en7523-askey-rtf8225vw.dts) — board DTS
  (silicon nodes adapted from the vGP-42X6V1; **our measured flash map**; MAC/SN/LED GPIOs
  are placeholders you fill from **your** unit).

## Brick warning

Writing the bootloader partition can brick the board **beyond any recovery** if the
hardware secure-boot eFuse is blown. Never write NAND without a verified dump **and a
UART recovery setup on hand**. Stabilize everything from RAM boot first. Keep stock in
slot A (`tclinux`) and only write OpenWrt to slot B (`tclinux_slave`).

## Next steps

- [ ] Build OpenWrt (base: `airoha_en7523` tree) with this board's DTS/profile
- [ ] UART (USB-TTL 3.3V, 4 pads on the PCB): confirm secure-boot/eFuse, `loady` OpenWrt U-Boot into RAM
- [ ] RAM-test OpenWrt (initramfs) → then `mtd write tclinux_slave`
- [ ] GPON bring-up (OMCI + optical calibration) → O5

## Credits / prior art (same EN7523/EN751221 family)

- **[its-nd64/econet-42x6-openwrt](https://github.com/its-nd64/econet-42x6-openwrt)** — vGP-42X6V1 board support + DTS template + UART tooling
- **[Cris7015/xr500v-openwrt](https://github.com/Cris7015/xr500v-openwrt)** — GPON **O5** in production on this silicon family
- **[cjdelisle/econet_xpon](https://github.com/cjdelisle/econet_xpon)** — standalone GPON driver
- **[gilsonolegario/px3321-en7523-notes](https://github.com/gilsonolegario/px3321-en7523-notes)** — EN7523 bootloader / optical BOB reverse engineering
- **jhbsz/airoha_xpon_en757x**, **Sirherobrine23** — xPON MAC/PHY driver work

*No credentials, serial numbers, MAC addresses or operator secrets are published here.
Fill per-unit values from your own device.*
