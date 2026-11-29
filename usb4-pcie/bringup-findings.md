# USB4, USB3 & Tunnelled PCIe Bring-Up Findings (`microsoft,romulus15`)

Verified hardware discoveries made while bringing up USB4, USB3 tunnelling, and PCIe tunnelling on the 15-inch Surface Laptop 7 (`X1E-80-100`, Linux `7.3.6`).

---

## 1. Unvoted Router USB PIPE Clock Causes Hard Reset on USB3 Tunnel Enable
- **Symptom:** Enabling host router USB3 adapter 5 reset the laptop ~50 ms later (2/2 runs without vote), whether `dwc3-qcom` was unbound or bound and awake.
- **Root cause:** `GCC_USB4_0_PHY_USB_PIPE_CLK` (`0x9f0a4`) and `GCC_USB4_1_PHY_USB_PIPE_CLK` (`0x2b0a4`) show status cleared (`0x0`, appearing active) once `dwc3-qcom` binds, while their enable bit stays `0`.
- **Verified fix:** Vote for the router's `usb_pipe` clock before creating any USB3 tunnel and release it after teardown. Confirmed clean on both ports (`0` resets).

## 2. Tunnelled USB3 Link Does Not Exit U2
- **Symptom:** SuperSpeed hubs behind the dock enumerate at 10 Gb/s / 5 Gb/s, then stall ~2 s later (`Failed to set U1 timeout to 0x0, error code -110`, root port stuck in `Link=U2`). Native untunnelled USB3 links are unaffected.
- **Verified fix:** Set an xHCI quirk when `usb4-host-interface` is an `X1E80100` router to disallow U2 on the tunnelled root link only (leaving U1/U2 enabled on downstream hubs and all native links). Confirmed lossless GbE traffic after 30–35 s idle on both ports.
- **Open:** Whether U2 exit fails in the router's USB3 adapter, the dock, or PIPE clock gating during link sleep (tested with one dock so far).

## 3. Native USB Controller Guest Handoff & Shutdown Double-Remove
- **Session handoff:** The router cold-start sequence runs with `dwc3-qcom` unbound, then re-binds `dwc3-qcom` as a guest once the router is up (before creating USB3 tunnels), and unbinds it before router stop.
- **Shutdown panic (`dwc3-qcom`):** Because `dwc3-qcom` sets `.shutdown = dwc3_qcom_remove` (clearing `drvdata` while leaving the driver bound) and sits later on `devices_kset` after re-bind, calling `device_release_driver()` from the router's `.shutdown()` ran `dwc3_qcom_remove()` a second time on `NULL` drvdata in PID 1 (reproduced 3/3 times).
- **Verified fix:** Skip guest `device_release_driver()` during system shutdown (`shutting_down` flag), leaving shutdown to driver core. Confirmed clean across dock-attached reboot. See [../upstream-reports/dwc3-qcom-shutdown.md](../upstream-reports/dwc3-qcom-shutdown.md).

## 4. GICv3 ITS Stalls Under Gunyah on External PCIe Hot-Unplug
- **Symptom:** Mapping either tunnelled PCIe root to the GIC ITS (`msi-map`) at EL1 allowed enumeration/MSI allocation, but unplugging the dock stalled the ITS command queue permanently (`ITS queue timeout`, matching the upstream `x1-el2.dtso` comment that Gunyah's ITS emulation is broken).
- **Verified fix:** Omit `msi-map` at EL1. Use the DesignWare controller's integrated MSI receiver (`msi0`–`msi7`) on the hinge port and legacy INTx on the trackpad port.

## 5. Hinge DesignWare iMSI-RX Requires `PARF_INT_ALL_MSI_DEV_0_7` in `PARF_INT_ALL_MASK`
- **Symptom:** With `PARF_INT_ALL_MASK` (`0x22c`) set to only `PARF_INT_ALL_LINK_DOWN` (`BIT(1)`), hinge endpoint MSI timed out on HD Audio (`1002:aae0`).
- **Verified fix:** Include `PARF_INT_ALL_MSI_DEV_0_7` (`GENMASK(30, 23)`) in `PARF_INT_ALL_MASK` when `pci->pp.use_imsi_rx` is true (matching mainline `pcie-qcom.c` for `x1e80100`).
- **Hardware proof:** The hinge-side GPU had its own edge-triggered DesignWare MSI. In the Radeon run, Linux assigned IRQ `336` to the GPU and IRQ `328` to root services. The GPU handler ran 41 times over the render client’s lifetime, including 20 entries during draw and readback. The P4 runs also delivered dedicated MSI and completed the last close. Linux IRQ numbers can vary across boots.

## 6. Planned Deauthorization Completion Timeout & Root-Port Disconnection Hazard
- **Symptom:** Writing `authorized=0` tore down USB4 PCIe tunnel adapters ~20 ms before `PARF_INT_ALL_LINK_DOWN` fired, logging root-port `CmpltTO` and failed AER recovery even with zero endpoint drivers bound and bus mastering off.
- **Verified fix:** Notify `pcie-qcom-usb4` (`qcom_usb4_pcie_tunnel_stopping()`) *before* disabling PCIe adapters to block outbound slave space (`PARF_ECAM_BLOCKER_EN`) and mark **only `port->subordinate`** disconnected (keeping the local on-SoC root port `0000:00:00.0` connected so `aer_irq()` cannot read `0xffffffff` and emit a spurious fatal AER error).
- **Hardware proof:** Clean teardown in `surface-laptop-7-usb4` (`v0.1.0-alpha`) with `"tunnel stopping, address space blocked"` and zero `CmpltTO` or failed AER recovery.

## 7. Trackpad-Side INTx Hotplug Self-Deadlock
- **Symptom:** With the trackpad-side root (`1c20000.pcie`) running on legacy INTx, unplugging deadlocked `pciehp`'s interrupt thread inside `pcie_bwnotif_remove() → free_irq()` on the shared INTx line.
- **Verified workaround:** Disable `bridge->native_pcie_hotplug = 0` on the INTx-only root complex; router teardown removes the PCI bus cleanly (~0.5 s).

## 8. Host-Side USB4 Retimer Scan Causes 0.2 s Fresh-Plug Arrival Drops
- **Symptom:** Without the quirk, ~4 in 10 fresh plugs (6 of 13 arrival sequences across both ports, up to 3 consecutive drops per plug) dropped the dock ~0.195 s after discovery and rediscovered it ~0.5–0.7 s later, causing tunnels created during that window to fail.
- **Control-channel trace:** About 0.11 s into the Thunderbolt core's host-side `tb_retimer_scan()`, the in-flight sideband transaction aborted early with a completion error (`RC=1, NR=0`, `-EIO`, at `105.8–106.8 ms` vs. the normal `~313 ms` `NR=1` `-ENODEV` timeout on held plugs), followed ~52 ms later by hot-unplug events on host lanes `0:2` and `0:3`.
- **Controlled A/B on one diagnostic boot (AG03, both ports):**
  - Stock host scan: **2 / 6** fresh plugs dropped.
  - Host scan addressing on-board retimer index 1 only: **4 / 9** dropped (ruling out absent index 2 as the sole trigger).
  - Host scan skipped (dock-side scan kept): **0 / 10** dropped.
  - Host scan skipped with a `1,490 ms` delay in its place: **0 / 11** dropped (proving the sideband traffic itself, not the earlier timing of CL/TMU/USB3 setup, is the trigger).
- **Verified fix (`surface-laptop-7-usb4` `v0.1.1-alpha`, patch 0025):** Add router quirk `QUIRK_NO_RETIMER_SCAN` for the X1E80100 host router (`05c6:0938`), skipping `tb_retimer_scan()` on host lane adapters while keeping device-router scans active. Nothing is lost on the host side because the on-board PS8830 retimers are driven over I2C and report unknown NVM format to USB4 scan.
- **Hardware proof:** **0 drops in 20 fresh plugs** across both ports (7 trackpad, 13 hinge; **0 / 41** combined with the diagnostic modes), with dock retimer `0-2:1.1` still discovered and USB 3 dock bring-up time dropping from **2.45 s to 0.96 s**.
- **Open:** Which specific sideband operation inside the host scan triggers the fault, and whether non-AG03 docks exhibit the same behavior.

## 9. System Sleep & Teardown Timings (Measured)
- **System sleep with dock attached:** Both USB3 and PCIe tunnels stop before sleep and rebuild on wake (~6 s for router start + ~4 s for SuperSpeed devices); the dock returns unauthorized on wake (safe default).
- **Dock USB 3 bring-up time (fresh plug):** ~0.96 s with `QUIRK_NO_RETIMER_SCAN` (`v0.1.1-alpha`), down from ~2.45 s before.
- **Unplug teardown to native USB3 return:** ~3 s (hinge with PCIe tunnel), ~0.5 s (trackpad with PCIe tunnel), ~40 ms (USB3 guest handoff only).
