# RTF8225VW — NAND flash map (measured)

256 MB SPI-NAND, erase block 0x20000. Offsets read from `/sys/class/mtd/mtdN/offset`
on a live unit (**not** computed — there is a BMT/factory gap before `reservearea`,
so cumulative math is wrong past `status`).

| mtd | name | offset | size | notes |
|---|---|---|---|---|
| 0 | bootloader | 0x0000000 | 0x0080000 | zloader/tcboot + secure-boot. **RO** |
| 1 | romfile | 0x0080000 | 0x0040000 | RO |
| 2 | kernel | — | 0x04DF749 | split-view of tclinux |
| 3 | rootfs | — | 0x13E0000 | split-view of tclinux |
| 4 | tclinux (slot A) | 0x00C0000 | 0x2800000 | stock image — do not write |
| 7 | tclinux_slave (slot B) | 0x28C0000 | 0x2800000 | **OpenWrt goes here** (FIT) |
| 8 | bootenv0 | 0x50C0000 | 0x0040000 | U-Boot env |
| 9 | bootenv1 | 0x5100000 | 0x0040000 | |
| 10 | defcfg | 0x5140000 | 0x0400000 | |
| 11 | bakcfg | 0x5540000 | 0x0400000 | |
| 12 | config | 0x5940000 | 0x0400000 | measured ✓ |
| 13 | status | 0x5D40000 | 0x0800000 | |
| — | (gap / BMT) | 0x6540000 | 0x0880000 | reserved — do not touch |
| 14 | reservearea | 0x6DC0000 | 0x0240000 | factory/calibration. RO. measured ✓ |
| 15 | coredump | 0x7000000 | 0x3C00000 | |
| 16 | persistentscript | 0xAC00000 | 0x0400000 | measured ✓ |
| 17 | unused | 0xB000000 | 0x3000000 | 48 MB free → candidate UBI overlay |

Boot selection: `bootflag` in bootenv (0 = slot A, 1 = slot B), `bootcmd=flash imgread 2048;bootm`.
