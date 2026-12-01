# ingres firmware platform

UEFI firmware overlay for the **POCO F4 GT** (`ingres`, Qualcomm **SM8450**).
The CI copies it into the `UniXNU/uefi-sheng` checkout, which supplies UniXNU,
DarwinBoot, the payload FAT driver and the EDK II packages. The overlay adds
only the ingres platform package and its boot-image config; it replaces the
stock Mu-Silicium `Platforms/Xiaomi/ingresPkg`, which is a vendor-hardware
platform rather than a UniXNU one.

## State

| Item | Value |
| --- | --- |
| SoC package | `Silicon/Qualcomm/WaipioPkg` (SM8450, 8 cores, GIC 0x17100000) |
| Vendor hardware | **off** (`INGRES_VENDOR_HW = 0`), no `Binaries/ingres` needed |
| Display | `SimpleFbDxe` on ABL's scan-out, 1080x2400, `0xB8000000 + 0x02B00000` |
| FD window | `0xA7100000` + `0x300000` |
| Boot image header | v4, 4096-byte pages |
| Base revision | uefi-sheng `b303410c8e401fc9419ae65a024356ed09a438ef` |

The minimal configuration produces a firmware volume with the UniXNU menu, the
XNU loader, the payload FAT driver and the shell, without any stock vendor
module. `Binaries/ingres` is only required for `INGRES_VENDOR_HW = 1` (stock
clock, RPMh, UFS, USB, charger and display drivers) and the ACPI tables.

## Provenance

- **Stock rows** of `Library/MemoryMapLib/MemoryMapLib.c` and
  `Library/ConfigurationMapLib/*`: the Mu-Silicium `ingresPkg` platform at the
  base revision above.
- **FD window** `0xA7100000 + 0x300000`: the same stock platform table, carried
  in `firmware/Resources/Configs/ingres.toml`.
- **High DRAM banks** in the memory map: the live ingress `/proc/iomem` and FDT
  ranges recorded in `notes/INGRES-PORT-STATUS.md` and `dts/ingres.dts`:
  `0x800000000 + 0x39700000`, `0x839D00000 + 0x01E00000`,
  `0x840000000 + 0x12EF63000`, reserved tail `0x96EF63000 + 0x1109D000`.
  They replace the stock `HYP Reserved` row exactly as the cupid SM8450 port
  does, because without a ConventionalMemory bank above 4 GiB DarwinBoot
  cannot allocate its kernel window.
- **Panel geometry** 1080x2400: the live FDT splash region; the stock ingress
  `ingres.dsc` reports the same dimensions.

The `DeviceBuild.py` is the Mu-Silicium device builder (stuart). The UniXNU CI
drives the EDK II `build` command directly, so it is kept only for a manual
stuart build and for documentation.

## Build

The device repository drives the build. Copy this overlay into the checkout,
then build:

```sh
rm -rf ../uefi-sheng/Platforms/Xiaomi/ingresPkg
cp -R firmware/Platforms/Xiaomi/ingresPkg ../uefi-sheng/Platforms/Xiaomi/ingresPkg
install -m 0644 firmware/Resources/Configs/ingres.toml \
  ../uefi-sheng/Resources/Configs/ingres.toml

./unixnu defconfig ingres_ios27_defconfig -D .
./unixnu fetch -D .
./unixnu build firmware -D . --uefi ../uefi-sheng
```

The expected output is
`Build/ingresPkg/{DEBUG,RELEASE}_CLANGPDB/FV/SILICIUM_UEFI.fd`, exactly
`0x300000` bytes.

## Not yet done

- Import ingress's stock UEFI modules into `Binaries/ingres` and enable
  `INGRES_VENDOR_HW = 1` (stock display chain, ACPI tables, raw files).
- Verify the memory map and FD base against a live ingress UEFI boot.
- ACPI/thermal/battery tables are omitted in the minimal build.
