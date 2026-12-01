# Ingress firmware overlay

This directory carries the POCO F4 GT / SM8450 board overlay for the
Mu-Silicium firmware checkout:

- `Platforms/Xiaomi/ingresPkg/` — the ingres platform package (`ingres.dsc`,
  `ingres.fdf`, include lists and memory/configuration map libraries).
- `Resources/Configs/ingres.toml` — the confirmed boot shim and UEFI FD window.

The overlay is copied into the firmware checkout before building. It is a
bring-up layer, not a built firmware artifact.
