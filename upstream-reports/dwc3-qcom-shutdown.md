# usb: dwc3: qcom: `.shutdown = dwc3_qcom_remove` leaves driver bound, causing double-remove panic if a parent unbinds it during shutdown

Draft upstream note for `linux-usb@vger.kernel.org`.
Observed on Linux `v7.3.6` (arm64, Snapdragon X Elite Surface Laptop 7) during system reboot with a USB4 dock attached.

**Scope:** nothing in mainline Linux triggers this. It needs a second driver that releases the bound `dwc3-qcom` device during system shutdown, which the out-of-tree USB4 host router driver for this laptop did. The report is a hardening suggestion for `dwc3-qcom`, not a mainline regression.

## Symptom

Rebooting with a USB4 dock attached panicked in PID 1 (`kernel_restart` → `device_shutdown`), reproducing 3/3 times before workaround:

```text
Unable to handle kernel paging request at virtual address fffffffffffffff0
pc : dwc3_qcom_remove+0x28/0x168 [dwc3_qcom]
  qcom_usb4_host_stop_hardware / qcom_usb4_host_nhi_shutdown / nhi_shutdown
  qcom_usb4_host_teardown / qcom_usb4_host_shutdown / platform_shutdown
  device_shutdown / kernel_restart
Kernel panic - not syncing: Attempted to kill init!
```

## Root Cause

- `dwc3-qcom` wires `.shutdown = dwc3_qcom_remove`.
- `device_shutdown()` invokes `->shutdown()` (`dwc3_qcom_remove()`), which tears down `dwc3_qcom` and clears `dev_set_drvdata(dev, NULL)`, **without unbinding the driver from the device** (as normal for Linux `->shutdown()`).
- When a USB4 host router driver re-binds the port's `dwc3-qcom` controller as a guest during a USB4 session, `dwc3-qcom` sits later on `devices_kset`, so `device_shutdown()` runs `dwc3_qcom_remove()` on it *before* the USB4 host router's `.shutdown()`.
- If the USB4 host router's `.shutdown()` then calls `device_release_driver()` on its guest `dwc3-qcom` device, driver core sees `dev->driver` still set and invokes `dwc3_qcom_remove()` a **second time** on `NULL` driver data (`qcom = platform_get_drvdata(pdev)` → `NULL`, faulting at `-0x10`).

## Current Status & Fix Direction

- **In our USB4 host driver:** Worked around by skipping `device_release_driver()` on the guest USB controller during system shutdown (`shutting_down` flag), leaving shutdown to driver core; confirmed clean on hardware.
- **In `dwc3-qcom` itself:** Worth auditing whether `dwc3_qcom_remove()` should guard `if (!qcom) return;` (or use a dedicated `.shutdown` callback that leaves drvdata/idempotency safe) so any driver-core or parent-triggered teardown after `.shutdown` cannot dereference `NULL`.
