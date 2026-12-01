# POCO F4 GT (ingres) Port Status

## Starting point

This checkout is a local branch of the Xiaomi 12 (`cupid`) UniXNU port. It is
only an SM8450 reference base; it is not an `ingres` port yet. The upstream
`cupid` work is still in progress and its README reports that XNU reaches BSD
init but cannot mount the root volume.

## Public device evidence

- The POCO F4 GT is `ingres` and uses Snapdragon 8 Gen 1 / SM8450.
- Project Silicium's `uefi-panther` has an `ingresPkg` platform. Its device
  configuration reports 1080x2400 framebuffer dimensions and a device-specific
  memory map. Its status page lists display, internal storage, side buttons and
  Windows boot as working; Linux boot is not working. This is UEFI status, not
  evidence of an iOS boot.
- The nearby UniXNU `cupid` port targets the same SoC, but has different board
  identity, display/touch configuration and an unfinished storage path.
- The public `ruik3z/kernel-ingres` source contains
  `devicetrees/qcom/ingres-sm8450.dtsi`; its ingress touch node uses ST FTS on
  QUPv3 SE4 SPI with IRQ GPIO 21.
- `dts/ingres.dts` now describes the live root identity and the largest
  contiguous FDT RAM bank, 0x840000000 + 0x140000000, with the reserved tail
  beginning at 0x96ef63000 and the live splash region at 0xb8000000.
- DTC 1.6.1 compiled `dts/ingres.dts` successfully against the pinned
  `UniXNU-sm8450-common` feed commit `156e46092b0afa00f5d3d8e4ebdb0b6a5a09a796`.

Sources:

- https://github.com/jiracipika/uefi-panther/tree/main/Platforms/Xiaomi/ingresPkg
- https://github.com/jiracipika/uefi-panther/blob/main/Status.md
- https://github.com/obaosp/UniXNU-cupid
- https://github.com/ruik3z/kernel-ingres

## Local device status

Git, Android Platform Tools and DTC are installed. The connected phone reported
`ro.product.device=ingres`, `ro.product.model=21121210G`,
`ro.board.platform=taro`, Android release `17`, hardware revision
`GL_MP_4.19.0`, `dtb_idx=2`, `dtbo_idx=3`, and verified boot state `orange`.
The live FDT reports model `Ingres based on Qualcomm Technologies, Inc SM8450`,
compatible `qcom,waipio-mtp`, `qcom,waipio`, `qcom,mtp`, five memory ranges,
and the splash region at `0xb8000000` with size `0x02b00000`. `/proc/iomem`
shows the largest range as `0x840000000-0x97fffffff`, with the reserved tail
starting at `0x96ef63000`. `/proc/meminfo` reported `MemTotal` of 7,380,524 kB. In fastboot,
`fastboot getvar unlocked` returned `yes`.

The phone was returned to Android with `fastboot reboot` and reappeared in
`adb`. Unprivileged reads of `/proc/iomem` and `/proc/device-tree/model` were
denied; no root command was attempted.

The `ingres.dts` source compiles but is not yet selected by `board.toml`.
`owned_memory_size` is intentionally still unset: `/proc/iomem` and `/memory`
describe physical RAM, while DarwinBoot needs a contiguous EFI
`ConventionalMemory` window. The public `uefi-panther` map is a reference and
has not been verified against the live UEFI handoff.

## Next gates

1. Connect the ingress DTS to a separate `ingres` board config and keep storage
  disabled for the first kernel-entry probe.
2. Obtain the EFI `ConventionalMemory` map from the ingress UEFI bring-up before
  selecting `owned_memory_size`.
3. Build and validate an `ingres` UEFI/XNU image before any device boot test.

No boot, userdata, recovery or UEFI partition has been written by this work.