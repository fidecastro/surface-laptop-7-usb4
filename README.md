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

**The first milestone passes on both ports (2026-11-27, build `208107e`).**
With the code in this repository and nothing else running: the dock is
discovered through the Linux USB4 stack, authorising it builds the PCIe
tunnel, the PCI core enumerates both Radeon functions, the HD Audio header
reads `0x01005001`, and unplugging with the tunnel up removes everything and
returns the port to native USB 3.

What that does not include: no driver is bound to the card (it has no IOMMU
protection here, so it is held), USB 3 tunnels are off by default because
activating one reset the laptop (`thunderbolt_qcom.native_handoff`, not yet
run on hardware, binds the port's USB controller into the session for
them), and the trackpad-side root complex runs on
INTx with native hotplug off because its MSI and link-down interrupts are
not known.

Shown on hardware with test modules that program the routers directly (not
with the code in this repository):

- Both USB4 host routers start and train a link to an AOOSTAR AG03 dock.
- Both ports carry a two-way PCIe tunnel at EL1; the root port reaches L0.
- Linux's PCI core enumerates the dock's switch and a Radeon Pro WX 2100 and
  assigns its BARs, including the 256 MiB BAR above 4 GiB.
- Memory-mapped reads from the card return real register contents, and one
  legacy interrupt from it was delivered and acknowledged.

What the patch series adds, on Omarchy's kernel at the commit in
`patches/BASE`:

| Patches | What |
| --- | --- |
| 0001–0011 | USB4 mode of the X1E combo PHY: Qualcomm's posted tables, the Surface's RX tuning and AUX blocks, and a staged start |
| 0012–0014 | Clock controller: the router clock sources as muxes, and the reset and mux operations the start-up needs |
| 0015–0016 | Host router driver: the X1E start-up sequence and `qcom,x1e80100-usb4` |
| 0017 | PS8830 retimer: USB4 allowed on a board that enables a router |
| 0018–0019 | Tunnelled PCIe: `qcom,x1e80100-pcie-usb4` and an enumeration-only mode for machines with no IOMMU |
| 0020 | Device tree for the Surface Laptop 7 (15 inch): both routers, both PCIe roots, the sideband pads |

Known limits of this first version:

- The port's USB controller is unbound while its router runs, so a dock's
  USB ports do not work.
- PCIe tunnelling only; no DisplayPort tunnelling.
- The router is stopped for system sleep and started again afterwards.
- Only one port can run its router at a time.
- With no IOMMU (see below) the tunnelled root complex starts only when
  asked to, and no driver binds to a device behind it by itself. With one,
  each function is let through only once it is seen to be translated.
- The retimers accept USB4 on both ports as soon as the device tree has a
  router. A USB4 device plugged into the second port while the first runs,
  or with the router firmware missing, gets no link at all, not a USB 3
  fallback.

First milestone: with the dock on the hinge-side port, the normal Linux USB4
stack discovers it, the PCI core enumerates both Radeon functions, and the
card's HD Audio header reads `0x01005001`, with no test runner involved. Then
the same on the trackpad-side port. The procedure is in
[`tests/first-milestone.md`](tests/first-milestone.md).

## Building and installing

```
scripts/build-test-kernel <omarchy-pkgs checkout> <work dir>
sudo scripts/install-test-kernel <work dir>/out <router firmware>
```

The first builds Omarchy's kernel recipe under the package name
`linux-omarchy-sl7usb4`, with the patches of Omarchy's device-tree package
and then this series applied. The second installs it next to the stock
kernel and adds a boot menu entry, "Surface Laptop 7 USB4 driver test",
which uses this repository's device tree. Nothing about the stock kernel or
its entries changes. Installing the package also makes Omarchy's automatic
entry for it, which boots the stock device tree and has no USB4.
`install-test-kernel --remove` takes the test entry out again; `pacman -R
linux-omarchy-sl7usb4` removes the package and its automatic entry.

The installer edits `/boot/limine.conf` and keeps a dated copy of the
previous one beside it. It refuses on a machine that enrolls a checksum of
that file.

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
