# USB4 on the Surface Laptop 7 (Snapdragon X Elite) under Linux

Work in progress. Nothing here is installable yet.

The goal is USB4 with PCIe tunnelling on the Microsoft Surface Laptop 7 15"
(`microsoft,romulus15`, X1E-80-100), far enough to run an external GPU in a
Thunderbolt dock, using the kernel's own Thunderbolt and PCI code.

## Approach

Omarchy's ARM64 kernel already carries a Qualcomm USB4 host-router driver and
a tunnelled PCIe root-complex driver, written for the Glymur SoC. This
repository adds X1E80100 support and the Surface board description to those
drivers as a patch series on top of Omarchy's kernel recipe. It is not a
kernel fork and not a separate driver.

| Directory | Contents |
| --- | --- |
| `patches/` | Kernel patches, applied after Omarchy's own series |
| `dts/` | Device-tree additions for the two USB4 ports |
| `scripts/` | Build, install and firmware-extraction helpers |
| `tests/` | What each milestone must show on hardware, and the recorded results |

## Status

Shown on hardware with test modules that program the routers directly (not
with the code in this repository):

- Both USB4 host routers start and train a link to an AOOSTAR AG03 dock.
- Both ports carry a two-way PCIe tunnel at EL1; the root port reaches L0.
- Linux's PCI core enumerates the dock's switch and a Radeon Pro WX 2100 and
  assigns its BARs, including the 256 MiB BAR above 4 GiB.
- Memory-mapped reads from the card return real register contents.

Not done: a registered Thunderbolt domain, hot unplug, interrupts from the
card, DMA, a GPU driver, suspend.

First milestone for this repository: with the dock on the hinge-side port,
the normal Linux USB4 stack discovers it, the PCI core enumerates both Radeon
functions, and the card's HD Audio header reads `0x01005001`, with no test
runner involved. Then the same on the trackpad-side port.

## Two things to know

**Firmware.** The router needs a firmware image that ships inside the
laptop's Windows driver package. It cannot be redistributed and is not in
this repository. A script will extract it from your own copy.

**DMA protection.** On this laptop's normal boot (EL1) the firmware keeps the
PCIe IOMMU to itself, so a tunnelled device is not confined by an IOMMU.
Until that is resolved, no driver for a tunnelled device binds automatically
and bus mastering stays off on tunnelled endpoints unless explicitly enabled.

## Credits

- [birkskyum/yoga-slim7x-usb4](https://github.com/birkskyum/yoga-slim7x-usb4):
  the first USB4 bring-up on this router, on the Lenovo Yoga Slim 7x.
- Jim Martin's Glymur USB4 stack in
  [omacom/omarchy-pkgs](https://github.com/omacom/omarchy-pkgs), which this
  work extends.
- Konrad Dybcio's Hamoa USB4 PHY series.
- Bench bring-up on the Surface done with OpenAI Codex; driver integration
  with Claude Fable 5.2.

Kernel patches are licensed GPL-2.0-only, like the code they modify.
