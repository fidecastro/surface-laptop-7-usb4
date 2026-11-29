# USB4 on the Surface Laptop 7 (Snapdragon X Elite) under Linux

Work in progress, for one laptop. It builds a test kernel that installs
beside the stock one; it is not something to run day to day yet.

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
| `patches/` | The kernel patch series, and `BASE`, the Omarchy recipe it applies to. The board description of the two USB4 ports is patch 0020 |
| `scripts/` | Build the test kernel package; install it beside the stock kernel |
| `tests/` | The procedure for each milestone, and the aids the procedures use |
| `docs/` | [Hardware results](docs/hardware-results.md), run by run; [findings](docs/findings.md), what was wrong and what the driver does about it; [parameters](docs/parameters.md) |

## Status

**The first milestone passes on both ports (2026-11-27, build `208107e`).**
With the code in this repository and nothing else running: the dock is
discovered through the Linux USB4 stack, authorising it builds the PCIe
tunnel, the PCI core enumerates both Radeon functions, the HD Audio header
reads `0x01005001`, and unplugging with the tunnel up removes everything and
returns the port to native USB 3.

**USB 2 and USB 3 through the dock work on both ports with no parameter set
(2026-11-27, build `c31dd26`).** On a plain plug the port's USB controller
is bound into the session, a USB3 tunnel activates, and an Ethernet adapter
behind two SuperSpeed hubs carries traffic without loss, also after the link
has idled. A PCIe tunnel runs beside it once the dock is authorised.
Unplugging with both up returns the port to native USB. System sleep with a
dock attached works by stopping the session and starting it again on wake;
USB returns by itself and the dock then needs authorising again for PCIe.
Two things made USB 3 work, both in the driver: the router's USB PIPE clock
is enabled before a tunnel is asked for (without it the laptop reset), and
the tunnelled link is kept out of U2 (it does not come back from it). See
[docs/findings.md](docs/findings.md).

**Alpha: a graphics card you trust can be given its driver.** There is no
IOMMU on this path, so a trusted function can read and write all memory; the
driver holds every function behind a dock until the administrator names one
in `trust`. The supported way to do that is the
[sl7-egpu](https://github.com/fidecastro/sl7-egpu) helper, which attaches one
function and puts it back before the dock is unplugged. Run so far, one dock
(AOOSTAR AG03): the stock `amdgpu` driver rendering on a Radeon Pro WX 2100 on
the hinge-side port (by hand and through the helper), and NVIDIA's proprietary driver on a Tesla P4 bound on
both ports, with checked CUDA work on each (hinge: bench runner; trackpad:
the helper, legacy interrupt). See
[docs/hardware-results.md](docs/hardware-results.md) and
[tests/egpu.md](tests/egpu.md).

What the milestone builds do not include: no driver is bound to the card (it has no IOMMU
protection here, so it is held, and PCIe enumeration needs
`pcie_qcom_usb4.allow_uncontained=1`); throughput has not been measured;
DisplayPort through the dock is untested; and the trackpad-side root complex
runs on INTx with native hotplug off because its MSI and link-down
interrupts are not known.

Milestones are tagged: `m1-pcie-enumeration` (`208107e`),
`m2-usb-controller-handoff` (`dd74a45`), `m3-usb3-traffic` (`7b63ba0`),
`m4-usb3-and-pcie-both-ports` (`1e8ad60`), `m5-usb-by-default` (`c31dd26`).
Each tag is the build that ran on the laptop for that result.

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
this repository; the installer takes the path of your own copy. It is
loaded into the router's memory at each start and nothing is written to
flash.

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
- Bench bring-up on the Surface, the firmware-table analysis behind the
  clock finding, and review and emulator testing of every revision of the
  lifecycle code: OpenAI Codex. Driver integration and the hardware runs
  recorded here: Claude Fable 5.2.

## Licence

- `patches/`: GPL-2.0-only, like the kernel code they modify
  ([LICENSES/GPL-2.0-only.txt](LICENSES/GPL-2.0-only.txt)). Patches taken from
  the work credited above remain their authors'.
- Everything else (`scripts/`, `tests/`, `docs/`, this file): MIT
  ([LICENSES/MIT.txt](LICENSES/MIT.txt)).
