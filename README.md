# USB4 / Thunderbolt for the Surface Laptop 7 15" on Linux

**TL;DR:** Yes — this is a **working Linux USB4 / Thunderbolt driver for the 15-inch Surface Laptop 7** (`microsoft,romulus15`, Snapdragon X Elite `X1E-80-100`). Plug a USB4 or Thunderbolt dock into either USB-C port and it stays connected cleanly (`0/20` drops, USB 3 up in ~1 second), sleep and wake work, and rebooting with a dock plugged in works. Authorize PCIe and you can drive an actual external GPU over tunnelled PCIe with MSI — verified on real hardware with stock `amdgpu` rendering on an AMD Radeon Pro WX 2100 (including surviving an idle cable pull and automatic replug) and **checked NVIDIA CUDA on both ports** through [`sl7-egpu`](https://github.com/fidecastro/sl7-egpu), plus **6,127 back-to-back CUDA launches over 90 seconds** on a Tesla P4 at sustained PCIe Gen 3 ×4.

The honest catch: it's an alpha 25-patch series that installs a test kernel *alongside* your stock kernel (so nothing breaks and you can always reboot back), the router firmware is a separate download from linux-firmware, and because retail firmware keeps the PCIe IOMMU locked away from Linux at EL1, tunnelled PCIe endpoints stay safely held until you explicitly opt in with [`sl7-egpu`](https://github.com/fidecastro/sl7-egpu). It runs, it's repeatable, and it's built for owners who know what they're plugging in.

---

## What works today (`v0.1.1-alpha`)

Measured on a 15-inch Surface Laptop 7 (`X1E-80-100`, retail Surface UEFI `175.361.235`, Linux `7.3.6`) with an AOOSTAR AG03 dock:

| Capability | Hinge-side port | Trackpad-side port |
| --- | --- | --- |
| USB4 router start, dock discovery, USB 2 & USB 3 tunnel (no parameters needed) | **Works** | **Works** |
| Freshly plugged dock stays connected (`0/20` drops across both ports; USB 3 up in ~1.2 s) | **Works** | **Works** |
| PCIe and USB 3 tunnels running together, clean unplug back to native USB 3 | **Works** | **Works** |
| System sleep and wake with a dock attached (USB 3 returns automatically; PCIe requires re-authorizing) | **Works** | **Works** |
| Reboot with a dock attached | **Works** | Not yet run |
| Endpoint interrupts | **DesignWare MSI** or legacy INTx | Legacy INTx only (at EL1) |
| AMD Radeon Pro WX 2100 (`amdgpu`, PCIe DPM off via `amdgpu.ppfeaturemask=0xfff7bffb`) | **Verified** (64/64 pixels, MSI, automatic attach & idle pull/replug via `sl7-egpu`) | Not yet run |
| NVIDIA Tesla P4 (NVIDIA `580.196.11` arm64, cooled) | **Verified** (checked CUDA via `sl7-egpu` automatic attach + 6,127 launches / 90 s on research bench) | **Verified** (checked CUDA via typed `sl7-egpu attach --no-msi`; automatic legacy-IRQ bind via `sl7-egpu`) |

Every submitted CUDA result and every rendered test image checked. The 90-second Tesla P4 workload sustained PCIe Gen 3 ×4 with flat error counters throughout compute, and the hinge-side WX 2100 runs passed cleanly with AMD PCIe dynamic power management disabled (`amdgpu.ppfeaturemask=0xfff7bffb`).

Want the full hardware numbers, register maps, and upstream reports? See [`surface-laptop-7-15in-facts`](https://github.com/fidecastro/surface-laptop-7-15in-facts).

---

## Good to know (the honest small print)

- **No DMA protection at EL1:** On retail firmware Linux runs at EL1 and has no IOMMU for devices behind the USB4 ports. Each tunnelled endpoint function therefore starts held (no driver bound, bus mastering off) until the administrator explicitly trusts it. A trusted function can read and write all of the laptop's memory — trust only hardware you own. The supported way to attach and cleanly detach an eGPU is [`sl7-egpu`](https://github.com/fidecastro/sl7-egpu).
- **Router firmware comes from linux-firmware:** The Qualcomm USB4 router needs a firmware image, which Linux loads into router RAM at runtime without touching flash. Since 2026-12-01 it is in [linux-firmware](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/tree/qcom/x1e80100/usb4.bin) as `qcom/x1e80100/usb4.bin` (version 2.2.71, redistributable under `LICENSE.qcom-2`). It is byte-identical to the image in the laptop's Windows driver package, which this driver was developed with, so either copy works. It is not included here; the install script takes the path to your copy, checks its SHA-256 and installs it under the name the driver asks for.
- **Do not let stock Nouveau probe a Tesla P4 here:** A stock Nouveau probe of a headless Tesla P4 reset the laptop (`sl7-egpu` uses the kernel's named-driver reservation so Nouveau never touches the card).
- **Dock link behavior (AOOSTAR AG03):** With this dock, the card-facing link can briefly dip to 2.5 GT/s (Gen 1) when NVIDIA first opens the card and return to 8 GT/s (Gen 3) before compute begins; at last close it can drop to Gen 1 and stay there. If a follow-up session starts badly, power-cycle the dock enclosure. On the Radeon Pro WX 2100, disabling AMD PCIe DPM (`amdgpu.ppfeaturemask=0xfff7bffb`) avoided the dip completely.
- **Still untested / alpha:** Pulling the cable while a GPU is actively in use or with NVIDIA's driver bound (tested twice with an idle bound Radeon — the laptop carried on and rendered again after replug), sleep or shutdown with a GPU still attached, DisplayPort tunnelling through a dock (plain USB-C DisplayPort Alt Mode works as before), second docks or other laptops, and the 13.8-inch Surface Laptop 7 (`microsoft,romulus13`).

---

## How it's built

Omarchy's ARM64 kernel already carries a Qualcomm USB4 host-router driver and a tunnelled PCIe root-complex driver written for the Glymur SoC. This repository adds X1E80100 support, the Surface Laptop 7 15" board description, the router USB PIPE clock and U2 fixes, the X1E80100 host retimer-scan quirk (fixing the 0.2 s arrival drops), clean shutdown/deauthorization teardown, and explicit per-function EL1 trust controls as a 25-patch series on top of Omarchy's kernel recipe. It is not a kernel fork and not a separate out-of-tree driver.

| Directory | Contents |
| --- | --- |
| `patches/` | The 25-patch kernel series, and `BASE`, the Omarchy recipe it applies to. Patch 0020 carries the Surface Laptop 7 15" USB4 board description; patch 0025 fixes the fresh-plug arrival drop |
| `scripts/` | Build the side-by-side test kernel package and install it next to your stock kernel |
| `tests/` | Step-by-step verification procedures and helper scripts |
| `docs/` | [Hardware results](docs/hardware-results.md), [engineering findings](docs/findings.md), and [module parameters & sysfs attributes](docs/parameters.md) |

---

## Building and installing

```bash
scripts/build-test-kernel <omarchy-pkgs checkout> <work dir>
sudo scripts/install-test-kernel <work dir>/out <router firmware>
```

`<router firmware>` is `qcom/x1e80100/usb4.bin` from linux-firmware: `/usr/lib/firmware/qcom/x1e80100/usb4.bin` (it may be compressed as `.zst`; decompress a copy first) once your `linux-firmware` package is newer than 2026-12-01, or the file downloaded from the linux-firmware repository until then.

`build-test-kernel` builds Omarchy's kernel recipe as `linux-omarchy-sl7usb4` with Omarchy's device-tree patches and this series applied. `install-test-kernel` installs it next to your stock kernel and adds a boot menu entry, **"Surface Laptop 7 USB4 driver test"**, using this repository's device tree. Nothing about your stock kernel or its boot entries changes. (Installing the package also creates Omarchy's automatic boot entry for it, which uses the stock device tree and does not enable USB4 — pick the dedicated test entry.)

To uninstall cleanly:

```bash
sudo scripts/install-test-kernel --remove
sudo pacman -R linux-omarchy-sl7usb4
```

The installer edits `/boot/limine.conf` and saves a dated backup alongside it. It refuses to modify `/boot/limine.conf` on a machine that enrolls a checksum of that file.

---

## Companion repositories

- **[`sl7-egpu`](https://github.com/fidecastro/sl7-egpu)** (`v0.2.0`) — Standalone Python tool (with optional plug-in auto-attach) to explicitly attach and cleanly detach an AMD or NVIDIA eGPU on top of this kernel.
- **[`surface-laptop-7-15in-facts`](https://github.com/fidecastro/surface-laptop-7-15in-facts)** — Curated hardware facts, EL1/EL2 DMA audit, benchmarks, dock measurements, and upstream Linux kernel reports.

---

## Credits

- [birkskyum/yoga-slim7x-usb4](https://github.com/birkskyum/yoga-slim7x-usb4): the first USB4 bring-up on this router, on the Lenovo Yoga Slim 7x.
- Jim Martin's Glymur USB4 stack in [omacom/omarchy-pkgs](https://github.com/omacom/omarchy-pkgs), which this work extends.
- Konrad Dybcio's Hamoa USB4 PHY series.
- **AI engineering & review team** (every hardware test ran on the author's own laptop):
  - **Claude Fable 5.2** — driver integration, lifecycle architecture, kernel patch series, and recorded hardware runs.
  - **OpenAI Codex** — hardware bench bring-up, firmware-table analysis, hardware validation, and emulator verification across lifecycle revisions.
  - **Antigravity / Neon (Google Gemini)** — driver & safety audits (iMSI-RX IOVA overlap, teardown and MSI fixes), root-cause analysis (Nouveau, AG03, AER FIFO settle race), and documentation/communications.
  - **Grok** — independent technical review and measurement/claim precision checks.

## Licence

- `patches/`: GPL-2.0-only, like the kernel code they modify ([LICENSES/GPL-2.0-only.txt](LICENSES/GPL-2.0-only.txt)). Patches taken from the work credited above remain their authors'.
- Everything else (`scripts/`, `tests/`, `docs/`, this file): MIT ([LICENSES/MIT.txt](LICENSES/MIT.txt)).
