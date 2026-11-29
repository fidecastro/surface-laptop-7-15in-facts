# AOOSTAR AG03 (Intel Barlow Ridge `8086:5786`) Card-Facing PCIe Slot: Gen 3 → Gen 1 Error Storm & Cross-GPU Measurements

The hinge-side and trackpad-side tests used an AOOSTAR AG03 connected over USB4 to the 15-inch Surface Laptop 7. Its USB4 router returned `0x57868087` in ROUTER_CS_0 on both ports (vendor `8087`, device `5786`). Linux Thunderbolt sysfs reported device-ROM IDs `8087:1234` and the names “Intel” and “TBT5”. The switch ports returned PCI ID `8086:5786`, listed as the Intel JHL9480 Barlow Ridge bridge. The card-facing link measurements below used Linux 7.3.6 with a WX 2100 or a cooled Tesla P4. The physical helper comparison tested the P4 on both USB4 ports. [PCI ID database](https://raw.githubusercontent.com/pciutils/pciids/master/pci.ids)

---

## Summary

The monitored PCIe counters stayed flat during the WX 2100 draws with PCIe dynamic power management disabled and during the P4’s 90-second CUDA run. In an earlier P4 trial, the root correctable count rose by 15 after open returned while both link ends sampled at Gen 3 ×4. That run stopped before CUDA. The samples do not establish when those errors originated.

The traces captured the following behavior around transitions of the card-facing link from Gen 3 ×4 to Gen 1 ×4 (2.5 GT/s). The component that initiated each transition remains undetermined.

1. Correctable PCIe link errors erupt immediately while the slot sits at Gen 1 (`RxErr` on the Intel downstream switch port with AMD; Data Link Layer Replay Timer Timeouts on the GPU with NVIDIA);
2. Roughly **62–364 ms after the Gen 1 transition**, the Intel downstream switch port's `LNKCTL2` Target Link Speed changes from **Gen 3 (`0x0043`) to Gen 1 (`0x0041`) with zero host PCI configuration writes**;
3. In the admitted CUDA run, the counters stabilized after open and remained flat throughout compute.
4. After unloading the GPU driver, degraded slot behavior can persist across fresh enumerations until the **AG03 enclosure itself is power-cycled**.

On the **AMD Radeon Pro WX 2100**, disabling only `amdgpu`'s PCIe Dynamic Power Management bit (`amdgpu.ppfeaturemask=0xfff7bffb`, clearing `PP_PCIE_DPM_MASK` bit `0x4`) kept the slot locked at Gen 3 ×4 and reduced PCIe errors from **1,402 to 0** across repeated verified draws.

---

## Cross-Card Measurements

### 1. AMD Radeon Pro WX 2100 (`amdgpu`, hinge-side USB4 port)

| Policy (`amdgpu.ppfeaturemask`) | Negotiated slot speed (`0000:02:00.0` ↔ `0000:03:00.0`) | Observed PCIe errors | Graphics & MSI result |
| --- | --- | --- | --- |
| Stock (`0xfff7bfff`, PCIe DPM on) — run 1 | Dropped Gen 3 ×4 → Gen 1 ×4 at +774 ms into bind (before any DRM open); Intel `LNKCTL2` later read Gen 1 | 54 correctable (`RxErr` on Intel port), 1 root replay timeout | Stopped by safety guard before draw |
| Stock (`0xfff7bfff`, PCIe DPM on) — run 2 | Dropped to Gen 1 ×4 at +758 ms into bind, stayed Gen 1 during idle | **1,397** correctable on Intel port (`1,402` during cleanup), 2 root replay timeouts | Stopped by safety guard before draw |
| **PCIe DPM off (`0xfff7bffb`) — INTx × 2 runs** | **Gen 3 ×4 in 678 / 678 paired samples** (bind, draw, close, 4 s idle, distrust) | **0 errors** across all 5 path functions | 64 / 64 RGBA pixels verified both runs |
| **PCIe DPM off (`0xfff7bffb`) — MSI run** | **Gen 3 ×4 in 339 / 339 paired samples** | **0 errors** across all 5 path functions | 64 / 64 pixels verified; 41 dedicated MSI interrupts delivered (20 during 5.17 ms draw-to-readback) |

### 2. NVIDIA Tesla P4 (`580.196.11` arm64, cooled, hinge-side USB4 port)

| Phase | Negotiated slot speed | Observed PCIe errors | Notes |
| --- | --- | --- | --- |
| Held baseline (driverless, after AG03 power cycle) | Gen 3 ×4 (all samples) | **0 errors** | Clean BAR0 reads (`0x134000a1`) |
| `nvidia.ko` bind & `/dev/nvidiactl` open | Gen 3 ×4 (all samples) | **0 errors** | — |
| Blocking `open(/dev/nvidia0)` (~1 s total) | Drops Gen 3 → Gen 1 at ~388–461 ms (`INTEL LNKCTL2` shifts `0x43 → 0x41` 62–153 ms later); returns to Gen 3 by ~980 ms | P4 DLL Replay Timer Timeouts climb during Gen 1 dip (~592–719), then **plateau flat** once back at Gen 3 | Reproduced with stock settings, `RMPcieLinkSpeed=0x80000000`, `0x80000004`, and `NVreg_EnablePCIeGen3=1` |
| **Sustained CUDA soak (90.010 s, dedicated MSI)** | **Gen 3 ×4 in 28,329 / 28,329 paired samples** | **0 new errors** on all 4 path functions (P4 flat at `719`, root flat at `847`) | **6,127 CUDA launches**, 95.73 MiB each way, **25,096,192 / 25,096,192 words verified**, 214 cumulative MSI handler entries by last close, zero Xids |
| Last `close(/dev/nvidia0)` & cleanup | Drops back to Gen 1 ×4; stays Gen 1 during cleanup | Replays resume at Gen 1 (reaching ~21.8k–24.4k total by teardown); no fatal/nonfatal errors, no Xids | With dedicated MSI, close returned cleanly in 254–277 ms (with shared legacy INTx, the AER burst previously starved `free_irq → __synchronize_irq`) |
| Fresh held enumeration *without* AG03 power cycle | Degraded | Correctables continued climbing (`165 → 225`) even driverless | **Cleared completely by cycling AG03 enclosure power** |

---

#### Physical NVIDIA helper test

On November 29, 2026, helper `e5020e7` and the kernel’s named-driver reservation bound a held P4 to a freshly loaded NVIDIA 580.196.11 driver on the hinge-side port. UVM loaded and the GPU’s dedicated MSI counted three interrupts by the first open. Both ends briefly reached Gen 1 ×4 at open, then sampled at Gen 3 ×4. The root reported 18 additional corrected errors after open returned. The observer stopped this attempt before CUDA. Detach restored the held function with bus mastering off, and native USB, internal storage and both tunnel power domains returned to baseline.

On a freshly power-cycled hinge-side retry, the same helper again bound the P4 and registered a dedicated NVIDIA MSI. Both the P4 and Intel slot sampled at Gen 3 ×4 just after first open. The root correctable count rose by 16 while the P4 replay count stayed at 739, so this attempt also stopped before CUDA. Both hinge-side runs restored the original host policies, native USB and the NVMe read control.

On the trackpad side, the same kernel and helper bound the same P4 with NVIDIA MSI disabled. Linux registered NVIDIA on INTA, GIC SPI 306 (hardware IRQ 338), shared with PCIe services. Ordinary detach refused while the NVIDIA control device was open and preserved the binding. After 515 ms of stable Gen 3 ×4 samples, NVML reported 7.5 GiB of framebuffer memory and CUDA created a context. The front root then reported one local correctable replay timeout. The observer stopped before loading the compute kernel. The P4’s own replay count stayed at 395 through that observation. Counts of shared-line handler entries cannot identify the source of each interrupt.

On a fresh trackpad-side retry, NVML reported 7.5 GiB. CUDA uploaded 16 KiB, ran a kernel on the P4 and downloaded 16 KiB. The CPU independently verified all 4,096 returned 32-bit words. Both ends of the card-facing link sampled at Gen 3 ×4 across compute. The monitored PCIe counters stayed flat and the P4 replay count held at 439. Linux recorded 13 additional entries into NVIDIA’s handler on the shared INTA line. The trace establishes handler invocation and cannot attribute individual interrupts to the GPU.

The helper refused ordinary detach with an open NVIDIA control client and again with a live CUDA context. Both refusals preserved the binding and trust. Last close returned and the card-facing link dropped to Gen 1 ×4 with replay timeouts again. Detach restored the held P4 with bus mastering off and its original runtime-power setting. The observer removed a newly created, empty `/dev/nvidia-caps` directory after module unload. Both native USB hub pairs and the NVMe control read passed, the dock was deauthorized and both tunnel power domains were off. The kernel journal showed no NVIDIA Xid, kernel oops or fatal AER in the retry interval.

## What the Traces Rule Out

- **Not host Linux PCI config writes:** A tracefs probe on `pci_generic_config_write` covering `PCI Command`, `Link Control`, and `Link Control 2` on both `0000:02:00.0` (Intel slot) and `0000:03:00.0` (GPU) — validated with positive-control Command writes and zero dropped events — recorded **zero host writes selecting Gen 1** on either device.
- **Not PCIe ASPM:** On the P4, both slot ends ran with **ASPM completely disabled** (`GPU LNKCTL=0x0008`, `INTEL LNKCTL=0x0c00`) and still hit Gen 1 replay storms; on the WX 2100, ASPM L1 (`0x2`) and Common Clock (`0x40`) were enabled, yet Gen 3 had zero errors.
- **Not PCIe Clock PM:** On the P4, replay timeouts had already reached `297` *before* `GPU LNKCTL` enabled Clock PM (`0x0008 → 0x0108`), and replays stopped completely at Gen 3 with Clock PM still enabled.
- **Not the USB4 tunnel rate:** USB4 sysfs reported two bonded `20.0 Gb/s` lanes in both directions across all runs.

---

## Reading PCIe AER Logs Clearly (Four Distinct Error Classes)

1. **Physical-layer Receiver Error (`RxErr`, correctable bit `0x0001`):** Bad symbol received at the port counting it. On the WX 2100, these landed on the Intel downstream port (`0000:02:00.0`) only while the slot was at Gen 1.
2. **Data Link Layer Replay Timer Timeout (correctable bit `0x1000`):** Transmitter retransmitting a TLP after receiving no ACK. On the P4, these climbed exclusively around the Gen 1 dips and stayed completely flat across 90 seconds of Gen 3 ×4 CUDA.
3. **Advisory Non-Fatal (correctable bit `0x2000`, with UR/RMA):** A refused MMIO read completing as `0xffffffff` (e.g., on an unconfigured/held device) — protocol refusal, not a signal-integrity fault.
4. **Completion Timeout after link-down (uncorrectable non-fatal).** The root logged this during planned deauthorization in a control run where the GPU had no driver and endpoint bus mastering stayed off. GPU-initiated DMA was unnecessary to reproduce the timeout. The requester remains unidentified. [Teardown measurement](../usb4-pcie/bringup-findings.md#6-planned-deauthorization-completion-timeout--root-port-disconnection-hazard)

Also note when sampling links: **`LNKSTA` (current negotiated speed) changes first; `LNKCTL2` (target link speed) lags by 60–360 ms.**

---

## Practical Guidance for AG03 Owners Today

- **AMD GPUs on Linux (`amdgpu`):** If you see `RxErr` floods, stutters, or link instability right after `amdgpu` loads on an AG03, test clearing `PP_PCIE_DPM_MASK` (`0x4`) in `amdgpu.ppfeaturemask` (e.g., `0xfff7bfff` → `0xfff7bffb`; note `ppfeaturemask` is a read-only module parameter `0444`, so set it at module load / boot).
- **NVIDIA GPUs on Linux:** Prefer dedicated MSI (`EnableMSI=1`) so any correctable AER bursts on a Gen 1 open/close transition cannot share an interrupt line with root-port AER and stall `free_irq` during close.
- **After a bad Gen 1 session:** If a card continues logging correctable errors on a fresh enumeration after unloading the driver, **power-cycle the AG03 enclosure** to reset the Barlow Ridge slot state cleanly.

## Open Questions

- **Second-host comparison (deferred):** We have not yet tested this same AG03 + P4/WX 2100 + cable on a second Thunderbolt/USB4 host (or the P4 in a native PCIe slot) to determine whether the Gen 1 failure follows the AG03 enclosure across hosts or involves an interaction specific to this host/dock pairing.
- **Wire-level initiator:** Config-space polling at ~20 ms and host write tracing rule out Linux host config writes, but cannot prove whether the first physical error preceded or followed the initial Gen 1 step at sub-millisecond granularity.

## Reports from other hosts

The AG03 manual recommends checking cable seating, reinstalling the graphics driver and selecting a high-performance host power plan when bandwidth is unexpectedly low. These are general Windows troubleshooting steps. [AG03 instruction manual, troubleshooting](https://manuals.plus/aoostar/ag03-thunderbolt-5-egpu-dock-manual)

One owner reported freezes with an RTX 2070 and RTX 3070 after NVIDIA driver installation on an Alienware laptop, then reported success on a Dell Thunderbolt 5 laptop. The Dell post leaves the GPU unspecified. The thread gives no card-facing PCIe speed or replay counters for either result. [AG03 owner’s Windows comparisons](https://egpu.io/forums/pc-setup/aoostar-ag03-with-thunderbolt-3-not-working/)
