# Host verification — ingress Stage 0 resolve (2026-11-28)

Host-side checks of the ingress board on a Windows host without WSL, Xcode or a
macOS runner. Nothing here is a device result: no ingress kernel, UEFI image or
iOS boot was produced or attempted.

## Environment and revisions

| Item | Value |
| --- | --- |
| Host | Windows, no WSL, no macOS/Xcode |
| Python | 3.14.10 |
| Git | 2.56.0.windows.4 |
| DTC | DTC 1.6.1 |
| Device repository | `8789241e196f57085b93507f1ff0709b562df1fa` (ingres on top of cupid `a4d7c12`) |
| UniXNU | `82b847c4ac3f68a57024b3082ffa3a03442defd9` |
| sm8450 feed | `156e46092b0afa00f5d3d8e4ebdb0b6a5a09a796` |
| xnu feed | `ac9718fb1af618d5ce8678d0dc6e8a58f252216f` |

The UniXNU checkout was created inside the host workspace, outside this
repository. Fetched sources stay in its `out/feeds/`; no Apple input and no
kernelcache is stored here.

## 1. Profile, defconfig and status

`scripts/install-os-profile.sh` only copies `profiles/os/ios-27.0.1-24A446`
into the checkout, so its equivalent was done by hand on Windows. Then:

```
$ python unixnu defconfig ingres_ios27_defconfig -D ../ios
== fetch https://github.com/obaosp/UniXNU-sm8450-common.git 156e46092b0a
== configuration ingres_ios27_defconfig -> .../out/ingres/ios-27.0.1-24A446/ingres_ios27/.config
```

```
$ python unixnu fetch -D ../ios
== fetch https://github.com/apple-oss-distributions/xnu.git ac9718fb1af6
== fetch https://github.com/apple-oss-distributions/libplatform.git b7ed7cf5cf7d
== fetch https://github.com/apple-oss-distributions/libdispatch.git 701f4d1a24ae
== fetch https://github.com/apple-oss-distributions/AvailabilityVersions.git 149b1777f3e8
== fetch https://github.com/microsoft/mu_basecore.git cfb93724a06f
== fetch https://github.com/apple-oss-distributions/libpthread.git 1f4f5265b319
== fetch https://github.com/ONLYA/corecrypto-2023.git 11fba65b12d8
== fetch https://github.com/apple-oss-distributions/IOStorageFamily.git 7edb88fbae29
== fetch https://github.com/apple-oss-distributions/IOHIDFamily.git e31e90a24c27
== wrote unixnu.lock
```

`unixnu fetch` added the missing `[source."sm8450"]` pin to `unixnu.lock`; the
rest of the lock already matched.

```
$ python unixnu status --json -D ../ios
schema_version = 2
name = "ingres"
configuration = "ingres_ios27_defconfig"
configured = true
output = .../out/ingres/ios-27.0.1-24A446/ingres_ios27
profiles = {arch: profiles/arch/arm64e, soc: out/feeds/UniXNU-sm8450-common-8c41b17c,
            os: profiles/os/ios-27.0.1-24A446, device: ../ios}
components: ArmCpu, ArmDTPlatform, DarwinBoot, XnuPrelink
patch_order: 82 patches, 12 of them from this repository
```

The 12 device patches are `no-assert-strings`, `image4-flags-shim`,
`fileset-register-report`, `stack-shift`, `panic-vinfo`,
`timers-avoid-trapped-physical-timer`, `ufs-probe`, `ufs-smmu`, `ufs-read`,
`diag-sysctl-oid`, `diag-gate-caller` and `source-storage-runtime`.

## 2. Device tree compile

```
$ dtc -I dts -O dtb -o build/ingres/ingres.dtb -i <soc>/dts dts/ingres.dts
$ echo $?
0
$ ls -l build/ingres/ingres.dtb
2943 bytes
```

The decompiled result carries the live identity and the measured ranges:

```
model = "Ingres based on Qualcomm Technologies, Inc SM8450";
compatible = "qcom,waipio-mtp", "qcom,waipio", "qcom,mtp";
memory@840000000  reg = <0x08 0x40000000 0x01 0x40000000>   /* 5 GiB */
memory@96ef63000  reg = <0x09 0x6ef63000 0x00 0x1109d000>; no-map
framebuffer@b8000000 reg = <0x00 0xb8000000 0x00 0x2b00000>; no-map
cpus: cpu@0..300 Cortex-A510 (E), cpu@400..600 Cortex-A710 (P), cpu@700 Cortex-X2 (P)
```

## 3. XNU patch series against the pinned source

The kernel step applies the whole selected series with `git apply` inside a
shared clone of the pinned xnu before preparing the source. That half was
reproduced without the macOS toolchain:

```
$ git clone --shared --no-checkout <soc>/../feeds/xnu-3199e8bc xnu-patchcheck
$ git -C xnu-patchcheck checkout --detach ac9718fb1af618d5ce8678d0dc6e8a58f252216f
$ for each of the 82 patches: git apply --whitespace=nowarn <patch>
all 82 patches applied cleanly
```

This is the first host check that pairs the restored `device:patches/xnu/series`
with the pinned xnu. Without that series the kernel would not receive the
Gunyah physical-timer fix at all.

## 3b. Device UniXNU patches against the pinned checkout

The macOS workflow applies `patches/unixnu/*.patch` to the UniXNU checkout
before resolving. Reproduced the same way, from the committed blobs:

```
$ git clone --shared --no-checkout <UniXNU> unixnu-patchcheck
$ git checkout --detach 82b847c4ac3f68a57024b3082ffa3a03442defd9
$ for each of patches/unixnu/*.patch: git apply <patch>
ok   0001-patch-xnu-entry-probe-skip-nm-headers.patch
ok   0002-ramdisk-find-fat-in-initrd.patch
ok   0003-panic-screen-trim.patch
ok   0004-owner-cache-diagnostic.patch
ok   0005-owner-boot-manifest-seeded.patch
ok   0006-boot-progress-panic-context.patch
ok   0007-data-seed-direct-size.patch
ok   0008-keystore-probe.patch
failed: 0 of 8
```

The first run found `0002-ramdisk-find-fat-in-initrd.patch` corrupt: the
ingres cutover had hand-edited it into a context line that does not exist in
the source (the hunk counts no longer summed) and left the label as
`CUPIDESP`. It is now rebuilt from the base blob with the `INGRESESP` label and
the matching `'I'` first-byte check; the applied
`UniXNURamDiskDxe.c` carries `Label[] = { 'I', 'N', 'G', 'R', 'E', 'S', 'E', 'S', 'P' }`.
Without this fix the first macOS run would have failed in the patch step.

On Windows the check has to use the committed LF blobs: Git for Windows has
`core.autocrlf=true`, so the working-tree copies of the patches carry CRLF and
`git apply` rejects them for the wrong reason.

## 4. Host limitation

`python unixnu tree -D ../ios` assembles the build tree with symbolic links and
fails on the unprivileged Windows host:

```
OSError: [WinError 1314] A required privilege is not held by the client
  unixnu/tree.py:27  link.symlink_to(...)
```

The DTS compile above reproduces the only part of that step this repository
needs to validate. `unixnu tree` itself does not compile the device tree; the
DTS is compiled by the payload step through `devicetree.compile_hardware`.
The macOS workflow therefore compiles the DTS with `dtc` explicitly.

## 5. Porting record

`python3 scripts/porting-record.py check --device ../ios` (from the pinned
UniXNU checkout) validates this file's areas, paths, components and evidence.

## What is still unproven

- No ingress XNU kernel has been built: the kernel step needs macOS/Xcode or
  the Linux toolchain.
- No ADT, payload, firmware volume or boot image exists; `owned_memory_size`
  stays unset until EFI ConventionalMemory is measured.
- No image has been sent to the phone, and the arm64e gates (PAuth key writes at
  EL1, PAC not trapped, native 4 KiB stage 1) are unmeasured on ingress.
