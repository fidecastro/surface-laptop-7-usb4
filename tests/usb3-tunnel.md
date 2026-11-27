# USB 3 through the dock: test procedure

Goal: with a SuperSpeed device behind the dock, a USB3 tunnel comes up, the
device runs at SuperSpeed on the laptop's own USB controller and passes
data, and unplugging gives the port back to native USB.

Passed on the hinge-side port on 2026-11-27 (see
[../docs/hardware-results.md](../docs/hardware-results.md), run 15), with
USB 3 link power management kept off from userspace. Not yet run on the
trackpad-side port.

A reset is the known failure of this step. Save work before every plug.

## Before

- Boot "Surface Laptop 7 USB4 driver test" with nothing in either port.
- A known SuperSpeed device behind the dock. An Ethernet adapter with a
  cable makes the traffic check unambiguous.
- As root:

```
echo 50 > /sys/module/thunderbolt_qcom/parameters/start_trace_ms
echo 50 > /sys/module/thunderbolt/parameters/bringup_trace_ms
echo Y  > /sys/module/thunderbolt_qcom/parameters/native_handoff
echo Y  > /sys/module/thunderbolt_qcom/parameters/usb3_tunnel
tests/capture-kmsg &
```

Leave the dock unauthorised: no PCIe tunnel is part of this test.

## Attach

Plug the dock into the port under test. Expected, in the capture:

1. `PIPE clocks, native, before the session: selector 0 …`
2. `router firmware running`, then `<controller> bound for the USB4 session`
3. `PIPE clocks, USB PIPE vote taken: … router branch 0x1`
4. `0:5 <-> 2:20 (USB3): activating`, both paths complete
5. `USB3 source adapter write returned, port / result 5 0` and
   `USB3 far-end adapter write returned, port / result 20 0`
6. The dock's hub and the device as `new SuperSpeed … USB device`

If the capture ends between 4 and 5, that is the reset this procedure
exists to catch: record the last line.

## Traffic

The device's driver must bind. If requests time out about two seconds after
enumeration (`Failed to set U1 timeout`, `error code -110`), the link has
gone to U2; see [../docs/findings.md](../docs/findings.md), finding 2, and
repeat with `tests/lpm-off-watch <controller>` started before the plug.

Send traffic through the device itself, not merely with it present: for an
Ethernet adapter, by interface name. Check its error counters.

## Detach

Unplug with traffic up. Expected: the USB3 tunnel is deactivated, the
router shuts down, the controller is unbound and bound again,
`PIPE clocks, USB PIPE vote dropped`, no task left in uninterruptible sleep.
Then plug a SuperSpeed device straight into the port: it runs at SuperSpeed.
