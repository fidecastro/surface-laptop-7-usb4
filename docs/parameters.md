# Parameters

All are module parameters, readable and writable under
`/sys/module/<module>/parameters/`. A parameter that a session reads when
it starts must be set before the dock is plugged in.

## `thunderbolt_qcom` (the router driver)

| Parameter | Default | Read | Meaning |
| --- | --- | --- | --- |
| `native_handoff` | Y | at session start | Bind the port's USB controller again once the router is up, and unbind it before the router stops. Needed for anything USB behind a dock. With it off the controller stays unbound for the session |
| `usb3_tunnel` | Y | at session start | Allow USB3 tunnels. Needs `native_handoff`. With it off, USB 2 behind a dock still works |
| `start_trace_ms` | 0 | each step | Log each router start-up step before it runs and wait this long. A bring-up aid |

## `thunderbolt` (the Thunderbolt core)

| Parameter | Default | Meaning |
| --- | --- | --- |
| `bringup_trace_ms` | 0 | Log each tunnel activation step before it runs and wait this long; with it set, the two sides of the USB3 adapter writes are also marked without a wait |

## `pcie_qcom_usb4` (the tunnelled PCIe root, built in)

| Parameter | Default | Meaning |
| --- | --- | --- |
| `allow_uncontained` | N | Start a tunnelled root that has no IOMMU. Every endpoint below it is then held: no driver, bus mastering off. Read when the root starts, so it can go back to N once the dock is authorised |
| `trusted_msi` | N | Let a function trusted through the `trust` attribute use MSI. With `N` it is kept to legacy INTx (required on the trackpad-side port at EL1); with `Y` it uses the hinge-side DesignWare MSI controller (verified with both `amdgpu` and `nvidia`). Read when a function is trusted |
| `hold_test` | N, read-only | With the device-tree property `qcom,usb4-hold-test` on another PCI host, apply the same hold there. For tests in an emulator |

## Attributes of a tunnelled root without an IOMMU

They are on the root's platform device (for the hinge-side port,
`/sys/bus/platform/drivers/qcom-pcie-usb4/1c28000.pcie/`), exist only while
that root runs, and are what [sl7-egpu](https://github.com/fidecastro/sl7-egpu) uses.

| Attribute | Access | Meaning |
| --- | --- | --- |
| `trust` | write, root | The name of one held function below this root, such as `0000:03:00.0`, optionally followed by a PCI driver's name, such as `0000:03:00.0 nvidia`. Lifts the hold of that function alone and binds a driver. With the function alone, the first registered driver that matches binds. With a driver's name, that driver binds or none does: no other driver can probe the function, and it stays reserved for that driver until it is distrusted. The named driver must be registered (`ENOENT` if not) and must list the function in its own ID table (`ENXIO` if not; IDs added at run time do not count). A third word, `reserve` (`0000:03:00.0 nvidia reserve`), also accepts a driver that is not registered yet: the function is then trusted and reserved with no driver bound and bus mastering off, and the driver of that name binds as it registers. This is for drivers that do not stay loaded unless they find a device while registering. The kernel cannot check the ID table of a driver that is not registered, so the caller must know the module is the right one. If no driver binds, the function is held again and the write fails. Other functions of the same card stay held |
| `distrust` | write, root | The name of a trusted function. Unbinds its driver with the link up, switches bus mastering off and holds it again |
| `trusted` | read | The functions trusted now, one per line |
| `trust_forms` | read | What `trust` accepts, one form a line: `function`, `function driver` and `function driver reserve`. Absent on kernels before patch 0024 |

Trust ends when the function is removed, by a deauthorisation, an unplug or
system sleep. What appears afterwards starts held.

## Kernel command line of the test boot entry

`thunderbolt.dyndbg=+p thunderbolt_qcom.dyndbg=+p pcie_qcom_usb4.dyndbg=+p`
turns on the debug messages the procedures in `tests/` rely on.
