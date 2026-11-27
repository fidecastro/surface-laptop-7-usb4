# First milestone: test procedure

Goal: the dock is discovered by the normal Linux USB4 stack, both functions
of the graphics card are enumerated with no driver bound and bus mastering
off, and unplugging gives the port back to native USB. First on the
hinge-side port, then on the trackpad-side port.

Passed on both ports on 2026-11-27, build `208107e` (see
[../docs/hardware-results.md](../docs/hardware-results.md), runs 5 to 10).
The failures met on the way were a reset and two unplug faults, all cleared
by a reboot. Nothing writes flash.

## Before

- Save work. Unplug the dock. No other USB4 experiment modules loaded.
- Boot the menu entry "Surface Laptop 7 USB4 driver test". Not the package's
  own automatic entry, which boots the stock device tree with no routers.
- `sudo tests/collect-state boot > 0-boot.txt`

Expected with no dock: both `…usb4` platform devices bound to
`qcom-usb4-host`, both USB controllers bound, no Thunderbolt domain. A USB
stick and a DisplayPort monitor work on both ports as before.

If a router is not bound, stop here and boot the normal entry. With this
device tree the Type-C driver waits for both routers, so plug orientation
and DisplayPort alternate mode do not work on either port until they are.

## Hinge-side port

1. Plug the dock in. Wait ten seconds.
   `sudo tests/collect-state plugged > 1-plugged.txt`

   Expected: `a600000.usb` unbound, a Thunderbolt domain with the host
   router `0-0` and the dock below it, `authorized=0` on the dock.

2. Allow enumeration without an IOMMU, then authorise the dock (use the
   dock's name from step 1):

   ```
   echo 1 | sudo tee /sys/module/pcie_qcom_usb4/parameters/allow_uncontained
   echo 1 | sudo tee /sys/bus/thunderbolt/devices/0-2/authorized
   ```

   Wait ten seconds. `sudo tests/collect-state tunnel > 2-tunnel.txt`

   Expected in PCI domain 0000: root port `17cb:0111`, five functions of the
   dock's switch `8086:5786`, and `1002:6995` and `1002:aae0` on bus 3. Both
   Radeon functions show `busmaster=0`, no driver, and
   `override=none-without-iommu`.

3. `sudo tests/read-hda-header 0000:03:00.1`

   Expected: `header 0x01005001`, bus mastering off.

4. Unplug the dock. Wait ten seconds.
   `sudo tests/collect-state unplugged > 3-unplugged.txt`

   Expected: no PCI domain 0000, no Thunderbolt domain, `a600000.usb` bound
   again. A USB stick works in the port.

5. Plug the dock in again and repeat steps 1 to 4 once: a second session
   must start from the same state as the first.

## Trackpad-side port

The same with `a800000.usb` and PCI domain 0001. The Thunderbolt names start
with `0-` here too: only one router runs at a time, and its domain is numbered
from zero again each time.

## If the laptop resets

The kernel log of the last seconds is lost with it. To find the step, boot
the test entry again and, before plugging the dock in:

```
echo 50 | sudo tee /sys/module/thunderbolt_qcom/parameters/start_trace_ms
sudo tests/capture-kmsg
```

The driver then names each start-up step and waits 50 ms before doing it, and
the capture forces every line to disk. Plug the dock in. After the reset the
last line of `/var/tmp/sl7-usb4-kmsg.log` names the step that did it.

For a reset while a tunnel is set up, the Thunderbolt core has the same aid:

```
echo 50 | sudo tee /sys/module/thunderbolt/parameters/bringup_trace_ms
```

USB3 tunnels are off on this laptop by default, because activating one reset
it. `echo 1 | sudo tee /sys/module/thunderbolt_qcom/parameters/usb3_tunnel`
before plugging in allows them again, for finding out why.

## Not part of this milestone

Binding `amdgpu` or the audio driver, which means unprotected DMA here;
interrupt delivery, which needs a handler; suspend with the dock connected;
the dock's USB ports, which stay dark while the router runs.
