# Findings

What was wrong, how it was found and what the driver does about it. The
runs are in [hardware-results.md](hardware-results.md).

## 1. The reset when a USB3 tunnel starts: an unvoted clock

Activating a USB3 tunnel reset the laptop within about 50 ms of the enable
of the host router's USB3 adapter. It did so with the port's USB controller
unbound and, later, with it bound and awake, at the same point.

The laptop's firmware power description for the port lists, among fifty
items, a router-side USB PIPE clock (`GCC_USB4_0_PHY_USB_PIPE_CLK`, and
`_1_` for the other port). Nothing in Linux enabled it. Its branch reports
"running" once the USB controller is bound, with its enable bit clear, so it
looked alive.

With the clock enabled through the clock framework before the first USB3
tunnel is asked for, the tunnel activates. Two runs without the vote reset;
two with it did not.

In the driver: the router node names the clock as `usb_pipe`; it is left out
of the clocks the router starts with, enabled before the domain is asked for
its USB3 tunnels and released after the session. If it cannot be had, no
USB3 tunnel is created. There is no switch to make one without it.

The firmware lists more that Linux does not vote for (router-side DP, PCIe
PIPE and P2RR2P clocks, regulators, interconnect paths). None has been
shown to matter yet. It is the first place to look for the next fault.

## 2. The stall two seconds after the tunnel comes up: U1/U2

With the tunnel up the SuperSpeed devices enumerate, and about two seconds
later requests to them time out (`Failed to set U1 timeout to 0x0, error
code -110`); the root port reports link state U2 and stays there.

With USB 3 link power management not permitted on any port of the path,
from the moment each port appears, the link stays in U0 and traffic passes.

The failing link is the tunnelled one, between the controller's root port
and the dock's hub. With the controller reporting that link as tunnelled,
the kernel's existing rule applies (no U1, U2 allowed) and the stall is
unchanged. With U2 also kept off on that one link
(`usbcore.tunnel_no_u2=1`), and every link below it left with U1 and U2,
the link stays in U0 through idle and traffic passes. A native link keeps
its power management with the switch on.

So this router's tunnelled USB3 link does not come back from U2. Why is not
known. Keeping it out of U2 is a workaround, at the cost of that link never
sleeping while a dock is attached.

In the driver (patch 0021, run on both ports): the USB
controller's driver sets an xHCI quirk when the router named by its
`usb4-host-interface` is an X1E80100 one, and the xHCI driver then declines
U2 for a device on a root port whose link is reported as tunnelled. No
parameter, and nothing changes for a native link or another platform.

## 3. No USB behind the dock at all: the controller was unbound

The router start that is known to work runs with the port's USB controller
unbound, and the first driver left it unbound for the whole session. So
nothing behind a dock could appear over USB, and a USB3 tunnel led to a
controller that was not there.

Now (`native_handoff`, on by default) the start is unchanged and the controller is bound
again once the router is up, before the Thunderbolt domain is registered.
The PHY driver only counts it: it is neither programmed nor stopped for it.
Before the router stops, the controller is unbound, and the PHY closes its
lanes to further users in the same step in which it finds none. If one
remains, nothing of the router is stopped; the stop is retried on every
Type-C event, on unbinds at the controller and every two seconds, and the
port is handed back when it completes. System sleep is refused meanwhile.

USB3 tunnels are not created when the domain starts. They wait until the
xHCI of the same session is bound and resumed.

Binding the controller pulses its block reset with the router running; the
router keeps answering (the dock is discovered afterwards).

## 4. Unplug stalls the whole machine: MSIs through the GIC ITS

The first board description mapped the tunnelled roots' MSIs to the GIC ITS.
On unplug the ITS command queue stopped ("ITS queue timeout", first on a
MAPD), and every interrupt operation in the system then waited out a
timeout.

At EL1 the hinge-side root has its own MSI interrupts (SPI 655, 657, 664,
668, 348, 349, 351, 702; link-down 167), as Qualcomm assigns them. The
board description now uses those and the DesignWare core's own MSI
controller. Neither root is mapped to the ITS.

## 5. Unplug deadlocks on the trackpad side: shared INTx and hotplug

The MSI and link-down interrupts of the trackpad-side root are not known, so
it runs on INTx. The root port's threaded hotplug handler then shares its
line with the bandwidth notification of a port below it, and removing that
port from the handler waits for the handler itself.

That root now has native PCIe hotplug off; the glue removes the devices when
the router stops. This is a workaround for the missing interrupts. A
read-only poll of the GIC distributor at an unplug showed no unknown line.

## 6. No IOMMU for tunnelled devices

At EL1 the firmware keeps the PCIe IOMMU. The tunnelled root starts only
with `pcie_qcom_usb4.allow_uncontained=1`, and every endpoint below it is
then held: no driver, bus mastering off. With an IOMMU each function would
be released once it is seen to be translated. Holding a card stops a
compliant card. It does not stop a hostile device.

## The hinge-side root's MSI target can be handed out as a DMA address

Found by source audit; nothing has been seen to go wrong, and nothing can at
EL1, where devices behind these roots have no IOMMU DMA domain.

The hinge-side root complex receives MSIs in the controller itself: the
DesignWare core takes every memory write to one bus address for an interrupt
and does not pass it on. Its config space is above 4 GiB, so that address is
one the DesignWare host code allocates. Nothing reserves it in the DMA
address space an IOMMU gives a device below the root. Once a device there is
translated, an allocation could land on it, and the device's write would be
swallowed.

In the driver: below a root complex that receives MSIs itself, the hold on a
device is not lifted, even when all its functions are translated. The
trackpad-side root uses INTx and is not affected. Lifting this needs a
reservation of the target in every DMA domain below the root, on discovery,
hot-add and rebind, which is not written.

## Smaller things

- System sleep: the router is not kept across it on this SoC. A session is
  stopped before the laptop sleeps and started again when it wakes, so the
  devices behind a dock disappear and come back, about ten seconds after
  the wake begins.
- A dock comes back from system sleep unauthorised, like a newly plugged
  one: its PCIe tunnel is not restored until it is authorised again. Safe,
  and something to settle before a tunnelled device is put to real use.
- On the way into sleep the Thunderbolt core logs "hop deactivation failed"
  for the USB3 tunnel: the disconnect command has already taken the dock
  away. Harmless so far.

- The tunnelled root does not train on its first attempt; the glue retries
  and it does.
- Lane bonding sometimes drops the link once before two lanes hold.
- Without a link-down interrupt the trackpad-side root never marks its
  address space blocked, so its removal runs against a dead tunnel.
- The boot clock is hours off until NTP on this kernel base.
- A black login screen appears on the test boot entry only. Not
  investigated.

## How the faults were found

- Two trace parameters name each start-up and tunnel-activation step before
  it runs and wait a set time, and a follower writes the kernel log to disk
  line by line. The last line on disk after a reset names the step.
- Before each revision ran on the laptop, the lifecycle code was exercised
  in an emulated ARM64 guest with modelled hardware. That found four
  defects in the stop and retry paths that never reached the laptop.
- Each hardware comparison changed one thing.

## 7. A dock is lost and found again right after it arrives: the retimer scan

A device router that has just been found was often lost 0.19 s later and
found again half a second after that, once, twice or three times before it
stayed. It happened on both ports, on about four fresh plugs in ten, with
nothing authorised; tunnels created in between failed.

A trace of the control channel showed the Thunderbolt core's retimer scan in
progress every time. About 0.11 s after the scan starts on the host's lane
adapter, the host router completes the sideband operation in flight with an
error that is not "no response", stops answering for the on-board retimer
that answered a moment before, and 50 ms later reports both lane adapters
unplugged.

Counted on one boot of a diagnostic kernel with a run-time switch, one dock
(AOOSTAR AG03), fresh plugs by hand:

| Retimer scan | Fresh plugs | Dropped |
|---|---|---|
| As in the core | 6 | 2 |
| Addressing retimer index 1 only | 9 | 4 |
| Not run on the host router | 10 | 0 |
| Not run, with a wait of the same length in its place | 11 | 0 |

So it is the sideband traffic of the scan on the host router's port, not the
time the scan takes and not the operation sent to an absent retimer index.
Patch 0025 adds a router quirk that skips the scan and sets it for this host
router (`05c6:0938`). Nothing is lost: the on-board retimers are PS8830s run
by their own Type-C driver, and the scan only reports their NVM format as
unknown. Device routers are still scanned.

Confirmed on a kernel built with the patch: 20 fresh plugs over both ports,
none dropped, the host router's ports not scanned and the dock's retimer
still found.

The time saved is small. An earlier version of this page gave 0.96 s from
the dock being found to USB 3 through it being up, against 2.45 s before.
That did not reproduce: measured again, the median was 1.22 s with the patch
(7.3.6-16 build, 7 arrivals, none dropped) and 1.36 s without it. The patch
is justified by the drops it removes, not by speed.

Not established: which sideband operation is the trigger, and whether the
host router, the on-board retimer or the dock's own retimer (also a PS8830)
is the part that reacts. One dock.

