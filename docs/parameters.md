# Parameters

All are module parameters, readable and writable under
`/sys/module/<module>/parameters/`. A parameter that a session reads when
it starts must be set before the dock is plugged in.

## `thunderbolt_qcom` (the router driver)

| Parameter | Default | Read | Meaning |
| --- | --- | --- | --- |
| `native_handoff` | N | at session start | Bind the port's USB controller again once the router is up, and unbind it before the router stops. Needed for anything USB behind a dock. With it off the controller stays unbound for the session |
| `usb3_tunnel` | N | at session start | Allow USB3 tunnels. Needs `native_handoff` |
| `usb_pipe_vote` | Y | when the tunnels are first asked for | Enable the router's USB PIPE clock for the session. Without it a USB3 tunnel reset the laptop. Off only to compare |
| `start_trace_ms` | 0 | each step | Log each router start-up step before it runs and wait this long. A bring-up aid |

## `thunderbolt` (the Thunderbolt core)

| Parameter | Default | Meaning |
| --- | --- | --- |
| `bringup_trace_ms` | 0 | Log each tunnel activation step before it runs and wait this long; with it set, the two sides of the USB3 adapter writes are also marked without a wait |

## `pcie_qcom_usb4` (the tunnelled PCIe root, built in)

| Parameter | Default | Meaning |
| --- | --- | --- |
| `allow_uncontained` | N | Start a tunnelled root that has no IOMMU. Every endpoint below it is then held: no driver, bus mastering off |
| `hold_test` | N, read-only | With the device-tree property `qcom,usb4-hold-test` on another PCI host, apply the same hold there. For tests in an emulator |

## `usbcore`

| Parameter | Default | Meaning |
| --- | --- | --- |
| `tunnel_no_u2` | N | Do not enable U2 on a USB3 link that is reported as tunnelled over USB4 (U1 is never enabled there). The links below it keep their policy. A bring-up aid; not yet run on hardware |

## Kernel command line of the test boot entry

`thunderbolt.dyndbg=+p thunderbolt_qcom.dyndbg=+p pcie_qcom_usb4.dyndbg=+p`
turns on the debug messages the procedures in `tests/` rely on.
