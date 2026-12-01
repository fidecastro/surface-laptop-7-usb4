# Hardware results

Every run of this driver on the laptop, in order. One machine: a Surface
Laptop 7 15" (X1E-80-100) with an AOOSTAR AG03 dock holding a Radeon Pro
WX 2100. Test kernel `7.3.6-6-omarchy-sl7usb4`. "Build" is the commit of this
repository the package was built from.

"Hinge side" is the USB-C port nearer the hinge (router 0, USB controller
`a600000.usb`, tunnelled PCIe root `1c28000`, PCI segment 0000). "Trackpad
side" is the other (router 1, `a800000.usb`, `1c20000`, segment 0001).

Runs 1–25 are from 2026-11-27; runs 26–32 are from 2026-11-28 to 2026-11-29. Raw captures are kept off this repository.

## Summary

| What | Hinge side | Trackpad side |
| --- | --- | --- |
| Router starts, dock discovered by the Thunderbolt core | yes | yes |
| PCIe tunnel, both Radeon functions enumerated, HD Audio header `0x01005001` | yes | yes |
| Unplug with the PCIe tunnel up, native USB 3 afterwards | yes | yes |
| USB controller bound during the session, dock's USB 2 devices enumerate | yes | yes |
| USB3 tunnel, SuperSpeed devices enumerate | yes | yes |
| Traffic through the USB3 tunnel, U2 kept off on the tunnelled link | yes | yes |
| PCIe and USB3 tunnels together, and unplug with both up | yes | yes |
| System sleep with a dock attached: session rebuilt on wake | yes (USB3 and PCIe) | yes (USB3 and PCIe) |
| All of the USB part with no parameter set | yes | yes |
| A driver bound to the graphics card (no IOMMU; trusted on the bench) | yes: `amdgpu` rendered offscreen (INTx & MSI, PCIe DPM off); Tesla P4 ran 6,127 verified CUDA launches over 90 s (MSI) | not attempted |
| A card given its driver through `trust` and [`sl7-egpu`](https://github.com/fidecastro/sl7-egpu) | Radeon Pro WX 2100 (`amdgpu`, PCIe DPM off `0xfff7bffb`, MSI): verified render + busy-detach + idle pull/replug recovery (runs 30, 32). Tesla P4 (`nvidia`, MSI): checked CUDA transfer + busy-detach through automatic attach (run 32) | Tesla P4 (`nvidia`, legacy INTx `--no-msi`): checked CUDA transfer + busy-detach via typed `attach` (run 29); automatic legacy-IRQ bind via `msi = auto` (run 32) |

## Runs

| # | Build | Port | Settings | Result |
| --- | --- | --- | --- | --- |
| 1 | `891c21f` | both | none; USB 3 hub and a DisplayPort monitor, both orientations | Native USB 3 and DP alternate mode work with the driver loaded |
| 2 | `891c21f` | hinge | dock | **Reset** about one second after the plug; nothing captured |
| 3 | `22165b3` | hinge | start trace | Router start completes (44 table entries, firmware running); **reset** later |
| 4 | `bcee74b` | hinge | start and tunnel traces | **Reset** located: 51 ms after the enable of the host router's USB3 adapter (port 5), tunnel 0:5 <-> 2:20 |
| 5 | `bcee74b` | hinge | `usb3_tunnel=0` | Dock discovered, no reset. Unplug clean, twice |
| 6 | `bcee74b` | hinge | + `allow_uncontained=1`, dock authorised | PCIe tunnel, root complex trains on the retry, both Radeon functions enumerated and held, header `0x01005001` |
| 7 | `bcee74b` | hinge | unplug with the PCIe tunnel up | Teardown completes, but the GIC ITS command queue stalls; machine unusable until reboot |
| 8 | `276bff8` | hinge | as 6 and 7 | Enumeration as before; unplug **clean**; USB 3 hub at 5 Gb/s afterwards |
| 9 | `276bff8` | trackpad | as 6 and 7 | Enumeration as on the hinge side; unplug **deadlocks** in the PCI port driver (desktop unaffected) |
| 10 | `208107e` | trackpad | as 6 and 7 | Enumeration; unplug **clean**; USB 3 hub at 5 Gb/s afterwards. A read-only poll of the GIC distributor shows no unknown line at the unplug |
| 11 | `dd74a45` | hinge | `native_handoff=1`, `usb3_tunnel=0`, PCIe not authorised | No reset. USB controller bound with the router up, dock discovered after it, dock's USB 2 hub enumerates. Unplug clean, USB 3 hub afterwards |
| 12 | `dd74a45` | trackpad | as 11 | Same |
| 13 | `dd74a45` | hinge | `native_handoff=1 usb3_tunnel=1`, hub and Ethernet adapter behind the dock | **Reset** at the same point as run 4, with the controller bound and awake |
| 14 | `7b63ba0` | hinge | + `usb_pipe_vote=1` | **No reset.** USB3 tunnel up; dock hub at 10 Gb/s, hub at 5 Gb/s, Ethernet adapter at 5 Gb/s. Two seconds later the link is in U2 and requests time out; the adapter's driver does not bind. Unplug clean |
| 15 | `7b63ba0` | hinge | as 14, with `usb3_lpm_permit` cleared on every port of the path as it appears | No reset. Link stays in U0. Adapter interface up at 1 Gb/s: pings without loss, an HTTP download, zero interface errors. Unplug under traffic clean; native USB 3 and traffic afterwards |
| 16 | `d5e1a8d` | hinge | clock vote by default; the controller reports the link as tunnelled; no userspace aid | No reset. Link reported "tunneled over USB4 link": U1 disabled on it, U2 enabled. **Stalls** as in run 14, root port in U2. Unplug clean |
| 17 | `d5e1a8d` | hinge | as 16 with `usbcore.tunnel_no_u2=1` | U1 and U2 disabled on the tunnelled link only; the links below keep both. Adapter's driver binds. Root link in U0 through 35 s idle; then pings without loss, an HTTP download, zero errors. Unplug under traffic clean. A device plugged straight in afterwards is reported native and keeps U1 and U2 |
| 18 | `1e8ad60` | hinge | no parameter for U2: the rule is an xHCI quirk set for this controller | Rule applies by itself: U1 and U2 off on the tunnelled link only. Traffic after 30 s idle, no loss, no errors |
| 19 | `1e8ad60` | hinge | same attachment, `allow_uncontained=1`, dock authorised | PCIe tunnel alongside the USB3 tunnel: both Radeon functions enumerated and held, header `0x01005001`, USB 3 traffic continues without loss. Unplug with both tunnels up clean, about 1 s |
| 20 | `1e8ad60` | trackpad | as 18, then as 19 | First USB3 tunnel on this port. Same results as the hinge side in both parts. Unplug with both tunnels up clean |
| 21 | `1e8ad60` | none | suspend to RAM and wake with no dock | Sleeps and wakes; the driver has nothing to do |
| 22 | `1e8ad60` | hinge | suspend and wake with the dock attached and USB 3 traffic up, cable untouched | The session is stopped before sleep (tunnel deactivated, controller handed back, clock vote dropped) and started again on wake: router up 6 s after the wake begins, SuperSpeed devices back 4 s later. Traffic then passes without loss. Unplug afterwards clean |
| 23 | `1e8ad60` | trackpad | suspend and wake with the dock attached and both tunnels up (USB3 traffic, PCIe authorised) | Both tunnels and the root complex are taken down before sleep. On wake the session starts again and USB 3 returns with traffic. The dock returns **unauthorised**: no PCIe until it is authorised again, after which both Radeon functions are enumerated and held as before. Unplug afterwards clean |
| 24 | `c31dd26` | hinge | **no parameter set**; then `allow_uncontained=1` and the dock authorised; then suspend and wake with both tunnels up | USB 3 works on a plain plug: controller bound, clock voted, tunnel up, traffic without loss after idle. PCIe beside it: both functions enumerated and held. Sleep and wake: USB 3 returns by itself, PCIe after authorising again. Unplug clean |
| 25 | `c31dd26` | trackpad | as 24 | The same in every part |
| 26 | `c31dd26`, `87e2891` | hinge | reboot with the dock attached and the USB3 tunnel up | **Kernel panic** in the device shutdown: the driver core had already shut the port's USB controller down, and the router's shutdown unbound it, running `dwc3_qcom_remove()` again on cleared driver data in PID 1. Seen three times; no panic with no dock attached |
| 27 | `e2ea3c8` | hinge | as 26 | Reboots cleanly: at system shutdown the router leaves the controller to the driver core |
| 28 | `a0fa78f` | hinge | Tesla P4, NVIDIA 580.196.11; `trust` written as `<function> nvidia reserve` by the sl7-egpu helper, then a fresh `nvidia` loaded; MSI | The reserved function is bound by `nvidia` as it registers and gets its MSI, twice. Both runs stopped by the bench error gate before CUDA (root corrected errors +18 and +16 after first open) |
| 29 | `a0fa78f` | trackpad | as 28 with `trusted_msi=N` (legacy INTx; no MSI on this root) | Bound. First run stopped at CUDA context creation on one replay timeout; after an enclosure power cycle, a checked CUDA transfer passed (4,096 of 4,096 words), link at 8 GT/s x4 during compute. `detach` refused twice while in use, then restored the hold; dock deauthorised, both tunnels down, native USB back. Link drops to 2.5 GT/s at last close, as on the hinge side |
| 30 | `a0fa78f` | hinge | Radeon Pro WX 2100, `amdgpu` with PCIe DPM off (`ppfeaturemask=0xfff7bffb`), trusted through sl7-egpu v0.1.0 with `--msi` | Offscreen render verified, 64 of 64 pixels; 45 MSIs; link at 8 GT/s x4 before the draw and for 4 s after close, no AER counts on the path. Audio function stayed held. `detach` refused while the render node was open, then restored the hold; dock deauthorised, native USB back |
| 31 | `24f143c` (patch 0025) | both | 20 fresh plugs by hand, 7 trackpad and 13 hinge, each left in until USB 3 was up | No arrival dropped (before: about 4 in 10 did, up to three times each). The host router's ports are not scanned for retimers; the dock's retimer is still found. USB 3 through the dock was recorded as up 0.96 s after the dock is found, against 2.45 s before; that timing did not reproduce (see the note below) |
| 32 | `24f143c` | both | sl7-egpu `9ecd2e5`, automatic attach on real plug events: Radeon Pro WX 2100 (hinge), Tesla P4 with NVIDIA 580.196.11 (hinge, MSI; trackpad, legacy interrupt chosen by the helper) | Every first plug event attached; no arrival dropped. Radeon: render verified twice, with a cable pull (driver bound, card idle) and replug in between and no kernel warning in the removal. P4, hinge: checked CUDA transfer, 4,096 of 4,096 words, link at 8 GT/s x4 during the work; link drops to 2.5 GT/s at last close as before. P4, trackpad: bound on the legacy interrupt; no CUDA client opened in this run |

**Timing of row 31, corrected 2026-12-01.** Measured again the same way (median time from the dock being found to USB 3 through it being up), the build without patch 0025 gave 1.36 s and a 7.3.6-16 build with it gave 1.22 s (7 arrivals, none dropped). The 2.45 s and 0.96 s figures above could not be reproduced and should not be quoted. The drop counts are unaffected.

## Measurements worth keeping

**Router start.** All 44 entries of the start-up table run; the firmware
reports its shared memory at `0xb3b0`; the NHI has three paths. Host router
`5c6:938`, adapters 1 (NHI), 2 and 3 (lane), 4 (PCIe), 5 (USB3), 6 and 7 (DP).
The dock is `8087:5786`, 20 Gb/s per lane, two lanes after bonding. The
retimers on both sides are PS8830 (`0x1da0:0x8830`). One "RX overflow for
ring 0" appears in every run, and "failed to enable CL states".

**PCIe.** The tunnelled root is `17cb:0111`; the dock's switch is four
`8086:5786` ports; the card is `1002:6995` with audio `1002:aae0`. BAR0 of
the card, 256 MiB, is assigned above 4 GiB. No I/O window. The upstream port
reports 2.5 GT/s x4, which is how tunnelled PCIe ports report themselves.
The root complex does not train on its first attempt ("root port reports no
card", "tunnelled link did not train (LTSSM 0x100)") and does on the glue's
retry, every time.

**Teardown times.** Unplug to native USB controller back: about 3 s on the
hinge side with a PCIe tunnel, 0.5 s on the trackpad side, 40 ms with only
the USB controller to hand back.

**PIPE clocks of the USB controller** (selector at GCC `0x39070`, branch of
the native PHY's PIPE clock at `0x39068`, branch of the router's USB PIPE
clock at `0x9f0a4`; trackpad side `0xa1070`, `0xa1068`, `0x2b0a4`):

| Point in a session | Selector | Native branch | Router branch |
| --- | --- | --- | --- |
| Native, before | 0 | `0x1` | `0x80000000` |
| Router up, controller unbound | 0 | `0x1` | `0x80000000` |
| Controller bound | 0 | `0x1` | `0x0` |
| Router USB PIPE clock voted for | 0 | `0x1` | `0x1` |
| Native, after | 0 | `0x1` | `0x80000000` |

Identical on both ports. The selector never moves. The router branch's
"off" status clears when the controller is bound, without a vote.

**USB3 tunnel activation (run 14).** Both paths and their credits complete
on both routers; the host adapter write returns 0; the dock adapter write
returns 0 one quarter of a millisecond after it is issued; the dock's hub
enumerates 250 ms later.
