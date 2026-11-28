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
- `dts/ingres.dts` describes the live root identity and the largest contiguous
  FDT RAM bank, 0x840000000 + 0x140000000, with the reserved tail beginning at
  0x96ef63000 and the live splash region at 0xb8000000.
- DTC compiled `dts/ingres.dts` against the pinned `UniXNU-sm8450-common` feed
  commit `156e46092b0afa00f5d3d8e4ebdb0b6a5a09a796`.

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

`owned_memory_size` is intentionally still unset: `/proc/iomem` and `/memory`
describe physical RAM, while DarwinBoot needs a contiguous EFI
`ConventionalMemory` window. The public `uefi-panther` map is a reference and
has not been verified against the live UEFI handoff.

No boot, userdata, recovery or UEFI partition has been written by this work.

## Update 2026-11-28: upstream integration and host verification

- The branch was integrated with the current cupid upstream (`a4d7c12`): the
  pinned UniXNU revision `82b847c4ac3f68a57024b3082ffa3a03442defd9`, recursive
  submodules, the owner-root/Data-seed code and the cupid firmware overlay are
  inherited. Ingress keeps its own board, profile, DTS and Stage 0 defconfig.
- The ingress cutover had dropped the `device:` XNU patch series from
  `board.toml`. It is restored: without `patches/xnu/series` the kernel would
  not receive `timers-avoid-trapped-physical-timer.patch`, the fix for the
  Gunyah-masked `CNTP_CTL_EL0` write that killed the earlier cupid boot.
- The board resolves on a Windows host without Xcode:
  `unixnu defconfig`/`fetch`/`status` report 4 components, the sm8450 feed at
  `156e4609`, and 82 ordered patches including the 12 device patches.
  `unixnu fetch` also added the missing `[source."sm8450"]` pin to
  `unixnu.lock`.
- `dts/ingres.dts` compiles with DTC 1.6.1 against the pinned feed to a
  2943-byte DTB carrying the live identity, one 5 GiB memory bank, the reserved
  tail, the splash region and the 4 E / 3 P / 1 X2 clusters.
- All 82 patches apply cleanly with `git apply` to the pinned xnu
  `ac9718fb1af618d5ce8678d0dc6e8a58f252216f`. `notes/host-resolve-2026-11-28.md`
  records the commands and outputs.
- `scripts/porting-record.py check --device ../ios` passes, with and without
  the `origin/main` base.
- `.github/workflows/macos.yml` is kernel-only for ingress: pinned UniXNU,
  device patches applied before the build, an explicit `dtc` compile of the
  ingress DTS, then the Stage 0 kernel. It stages no package, firmware, payload
  or boot-image step, because ingress has no firmware overlay and no measured
  EFI window.
- The fork's `main` was fast-forwarded to `a4d7c12` so the porting-record CI
  compares against the shared upstream base instead of a stale branch point.

`unixnu tree` itself cannot assemble its symlinked tree on the unprivileged
Windows host (`WinError 1314`); the DTS compile above reproduces the part of
that step this repository needs to validate. That command only assembles the
tree - the device tree is compiled by the payload step - so the macOS workflow
now compiles `dts/ingres.dts` explicitly.

## Next gates

1. Run `.github/workflows/macos.yml` for the first ingress Stage 0 kernel build
   and record the prelink stub/missing counts.
2. Import an ingress UEFI overlay, build the firmware and capture its EFI
   `ConventionalMemory` map before selecting `owned_memory_size`.
3. On the device, pass the arm64e gates (PAuth key writes at EL1, PAC not
   trapped, native 4 KiB stage 1) and then boot a reviewed temporary image.
