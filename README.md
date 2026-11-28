> [!WARNING]
> **Work in progress — ingress has not booted XNU yet.**
>
> This checkout is being adapted for the POCO F4 GT (`ingres`, SM8450). The
> current ingress DTS compiles, but the board config, UEFI integration, XNU
> build and device boot are not yet verified.
>
> Do not flash boot, userdata or UEFI partitions. Any future device test must
> use a reviewed temporary `fastboot boot` image.

# UniXNU ingress - iOS 27 on the POCO F4 GT

Bring-up of **iOS 27.0.1 (24A446, arm64e)** on the **POCO F4 GT** (`ingres`,
Qualcomm **SM8450**), presented to iOS as an **iPhone 16 Pro Max**
(`iPhone17,2`, `D94AP`).

This is a phone port, so it uses an **iPhone-flavoured** OS profile. It does
**not** boot the iPadOS 27 profile that ships in UniXNU main: different IPSW,
original kexts and product identity.

The repository is a local branch of the Xiaomi 12 (`cupid`) port and tracks its
upstream work: the SM8450 XNU fixes, the owner-root/SystemOS chain and the
sheng firmware overlay all start there. Everything that is device-specific —
identity, memory bank, touch and panel — is ingress.

## Bring-up Status

The first host-side ingress DTS is based on the live FDT and the pinned SM8450
SoC source. It selects the largest contiguous 5 GiB RAM bank and records the
reserved tail. The ingress board manifest uses a Stage 0 kernel config with
storage, display and GPU disabled. No ingress kernel or UEFI image has been
built, and no iOS boot has been attempted.

## Hardware

| Block | ingress |
| --- | --- |
| SoC | SM8450 (Snapdragon 8 Gen 1), 8 cores: 4x A510, 3x A710, 1x X2 |
| RAM | 8 GiB LPDDR5 (live `MemTotal`: 7,380,524 kB) |
| Storage | UFS 3.1; UFS HC `0x1d84000`, QMP PHY `0x1d87000` |
| Display | 1080x2400, 120 Hz, live splash region at `0xb8000000` |
| Touch | STMicroelectronics FTS over QUPv3 SE4 SPI, IRQ GPIO 21, reset GPIO 20 |
| GPU | Adreno 730 `0x3d00000`, GMU 730.1 `0x3d6a000`, SMMU `0x3da0000` |
| Identity | Live model `Ingres based on Qualcomm Technologies, Inc SM8450`; bootloader unlocked |

Sources: `dts/ingres.dts`, live Android FDT, and
[`ruik3z/kernel-ingres`](https://github.com/ruik3z/kernel-ingres).

## Structure

| Path | Contents |
| --- | --- |
| `board.toml` | Format 2 board: SM8450 source, iOS 27 profile, stage-0 components |
| `profiles/os/ios-27.0.1-24A446/` | The iPhone17,2 iOS 27 profile |
| `configs/ingres_ios27_defconfig` | Stage-0 iOS 27 kernel configuration |
| `dts/ingres.dts` | Selected SM8450 RAM bank, splash tail and CPU clusters |
| `feeds.toml` | Pinned [`UniXNU-sm8450-common`](https://github.com/obaosp/UniXNU-sm8450-common) source |
| `drivers/`, `package/`, `patches/` | Inherited SM8450 XNU fixes; no ingress device driver exists yet |
| `firmware/` | Upstream cupid firmware overlay; **no ingress overlay yet** |
| `notes/` | Device evidence, port status and the cupid reference record |
| `porting.toml` | Per-area inputs, findings, limits and next action |
| `scripts/install-os-profile.sh` | Copies the iOS 27 profile into a UniXNU checkout |

## Why a shipped profile

UniXNU resolves `profiles/os/<name>` from its own checkout and main has only
`ipados-17.7.11`, `ipados-26.5.2` and `ipados-27.0.1`. The iPhone 27 profile
here is built from the iPhone17,2 27.0.1 kernelcache (`xnu-13432.2.10~2`) and
XnuPrelink's retargeted 24A446 fixture: iPhone17,2 IPSW pins, the AMFI
early-init wrapper `0xfffffff00921000c`, the iPhone prelink roots (no
`IOHIDEventDriver` bundle), and the OS/SystemOS volume UUIDs and image digests
from the macOS AEA pass. `patches/xnuprelink/fileset-cupid-24A446-symbols.json`
binds the reviewed functions and the 13 vnode descriptors (the fixture is keyed
by the 24A446 kernelcache, so it is device-neutral).
`scripts/install-os-profile.sh` installs the profile before `defconfig`.

## Build (host)

CI pins UniXNU at the sheng reference revision. On a host with the UniXNU
checkout:

```sh
git clone https://github.com/UniXNU/UniXNU ../UniXNU
git -C ../UniXNU checkout 82b847c4ac3f68a57024b3082ffa3a03442defd9
scripts/install-os-profile.sh ../UniXNU
cd ../UniXNU
./unixnu defconfig ingres_ios27_defconfig -D ../ios
./unixnu fetch -D ../ios
./unixnu status --json -D ../ios
./unixnu tree -D ../ios                          # compiles the ingress DTS
./unixnu build kernel -D ../ios                  # Xcode + iphoneos SDK
```

Full images need an ingress UEFI build and a measured EFI ConventionalMemory
map. `owned_memory_size` is intentionally unset until that map is captured.

```sh
scripts/package.sh --os ios-27.0.1-24A446 --uefi ../uefi-ingres
```

## CI

`.github/workflows/macos.yml` resolves ingress, compiles the DTS and builds the
Stage 0 kernel on a `macos-26` runner. It uploads the prelink report and the
text logs. It has not yet run for ingress. Package and userdata workflows
remain disabled until ingress UEFI and storage are validated.

## Status

| Area | State |
| --- | --- |
| Board configuration | `host-verified`: `unixnu defconfig`/`fetch`/`status` resolve ingress (4 components, 82 patches) |
| Device tree | `host-verified`: DTC 1.6.1 compiles `dts/ingres.dts` (2943-byte DTB) |
| XNU patch series | `host-verified`: all 82 patches apply to the pinned xnu `ac9718fb` with `git apply` |
| Kernel build, firmware, storage, display, input, GPU, network, audio, power | `planned` |

`notes/host-resolve-2026-11-28.md` records the commands, revisions and outputs
of the host checks. The build host is Windows without WSL; the XNU build
requires a macOS/Xcode runner, and the macOS workflow has not run for ingress
yet. The phone is available over ADB and has an unlocked bootloader. No
partition has been written.

## Documentation

- [Porting](https://unixnu.com/porting/) · [arm64e profiles](https://unixnu.com/porting/arm64e)
- [Device repository](https://unixnu.com/porting/device-repository) · [Records](https://unixnu.com/porting/records)
- [Building](https://unixnu.com/building) · [Bring-up](https://unixnu.com/porting/bring-up)
- [UFS](https://unixnu.com/porting/ufs) · [Display](https://unixnu.com/porting/display) · [Input](https://unixnu.com/porting/input)

Released under the BSD-2-Clause-Patent License.
