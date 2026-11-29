# A trusted graphics card behind the dock

What this checks: with nothing set, a card behind the dock stays held; one
command binds the graphics function's stock driver and nothing else; a draw
runs on the card; one command puts everything back; and deauthorising the
dock no longer ends in a completion timeout.

There is no IOMMU for tunnelled PCIe on this laptop at EL1. A trusted
function can read and write all memory. Use a dock and a card you own, save
your work first, and never unplug the dock while a function is trusted.

## Before

- Booted on the "Surface Laptop 7 USB4 driver test" entry, dock unplugged.
- `sudo tests/capture-kmsg <file>` running in another terminal.
- `cat /sys/module/pcie_qcom_usb4/parameters/allow_uncontained` reads `N`.

## Default: held

1. Plug the dock in. `sl7-egpu status` reports the dock as not
   authorised and no tunnelled root.
2. USB devices behind the dock work as in `tests/usb3-tunnel.md`.

## Attach

3. `sudo sl7-egpu attach`. It authorises the dock with the admission
   parameter set only for that moment, waits for the graphics function,
   and writes its name to the root's `trust` attribute.
4. Expect: the graphics function bound to its driver (`amdgpu` for the
   Radeon) with bus mastering on; the audio function still `held`, no
   driver, bus mastering off; `allow_uncontained` back at `N`.
5. In the kernel log: "trusted by the administrator with no IOMMU" for the
   one function, and no AER message from the root port.
6. A draw on the card: `DRI_PRIME=1 glxinfo -B` (or `eglinfo`) names the
   card, and `DRI_PRIME=1 glmark2 --off-screen` completes.

## Detach

7. `sudo sl7-egpu detach`. If it reports the card as open by the
   compositor, log out of the desktop and run it from a text console; do not
   unplug.
8. Expect: "held again" for the function, then the dock deauthorised, then
   "The dock can be unplugged".
9. In the kernel log, between "deactivating" and the removal of the root:
   "tunnel stopping, address space blocked", and **no** "CmpltTO" and no
   "device recovery failed". This is the change that needs confirming.
10. Unplug. The port returns to native USB.

## Variations

- **No driver for the card.** Trust a function whose module is not
  installed: the write fails, the function is held again.
- **MSI.** `sudo sl7-egpu attach --msi` allows MSI for that one
  trust and leaves `trusted_msi` as it was. Verified on the hinge-side port
  with a Radeon Pro WX 2100 (`amdgpu`, `amdgpu.ppfeaturemask=0xfff7bffb` —
  PCIe DPM off) through `sl7-egpu`, leaving the audio function held.
- **NVIDIA, compute only.** See `docs/nvidia.md` in the [sl7-egpu](https://github.com/fidecastro/sl7-egpu) repository.
- **Sleep.** Detach before sleep: closing the lid while a GPU is still
  trusted tears down the tunnelled root complex during `PM_SUSPEND_PREPARE`,
  which hot-unplugs the GPU under a running desktop session. After wake the
  dock is unauthorised and nothing is trusted.
- **Trackpad-side port.** Runs on legacy INTx at EL1 (`--no-msi`); verified
  through `sl7-egpu` with a Tesla P4 (NVIDIA `580.196.11`, checked CUDA
  transfer and busy-detach checks). Radeon on the trackpad side has not yet
  been run.

## Without hardware

`tests/fixtures` in the sl7-egpu repository runs the tool against a simulated sysfs and a
stand-in for the kernel: the Radeon path, the NVIDIA path, a driver that is
missing, a competing driver, a compute client with no DRM node, and the
rollback of a failed attach. It needs neither root nor a dock.
