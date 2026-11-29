# EL1 vs. EL2 Trade-Offs on Surface Laptop 7 (`microsoft,romulus15`)

High-level conceptual overview of ARM64 exception levels on retail Snapdragon X Elite Surface hardware under Linux. This note describes architectural facts and known community trade-offs; it does not provide procedures for unsupported EL2 launch workarounds.

---

## 1. Why EL2 Matters Here

On `x1e80100`, ARM64 **EL2** (hypervisor privilege) is not only about KVM virtualization — it controls ownership of the **PCIe SMMUv3 (`0x15400000`)** and hardware **GICv3 ITS**.

- On the 15-inch Surface with retail UEFI `175.361.235`, the EFI trial measured EL1 on entry after both a warm restart and a cold start. It returned to the boot manager before Linux started. The device-tree overlay describes hardware for a kernel that has already entered at EL2. It cannot change the entry level.
- While Gunyah occupies EL2, `pcie_smmu` is closed to EL1 Linux and Gunyah's ITS emulation stalls on external PCIe hot-removal.
- The factory recovery and installation images contain `tcblaunch.exe`. With the WX 2100 enumerated, Windows Recovery reported Hyper-V root-partition privileges and a selected hypervisor IOMMU provider. The diagnostic did not trace the launch handoff or establish the Radeon functions’ individual DMA domains.

---

## 2. Known Trade-Offs (EL1 vs. EL2 on X1E / Surface Hardware)

| Capability / Subsystem | Retail EL1 (Measured on `romulus15`) | EL2 evidence and open measurements |
| --- | --- | --- |
| **External USB4 PCIe DMA isolation** | Unavailable (`pcie_smmu` closed to HLOS; explicit opt-in unprotected DMA only) | Possible if Linux owns `pcie_smmu` (`0x15400000`) with external segment `0`/`1` `iommu-map` and `SIDSIZE >= 19` *(unmeasured on `romulus15`)* |
| **GICv3 ITS on external PCIe** | Broken under Gunyah on hot-unplug (hinge uses DesignWare iMSI-RX; trackpad uses INTx) | Hardware GICv3 ITS directly owned by Linux *(unmeasured on `romulus15`)* |
| **Deep system sleep** | Deep sleep drew 0.347 W over 9.1 h with the wake-source workaround. With that setup, the power button wakes the laptop. [EL1 sleep conditions](../hardware/everyday-status.md) | Unmeasured on `romulus15`. A Surface Pro 11 tester measured 880 seconds in `s2idle` at EL2. Deep sleep on the laptop remains an open test. [Surface Pro 11 report](https://lists.openwall.net/linux-kernel/2026/10/18/851) |
| **Hardware video decode (`iris`)** | Available | Disabled in upstream `x1-el2.dtso` |
| **Compute DSP (`cdsp`)** | Available | CDSP operation at EL2 is unmeasured on `romulus15` |
| **ADSP & USB-C Type-C continuity** | Both ports depend on the running ADSP for Type-C events | The generic overlay from `8ba94ea5c001` passed the offline Surface board check. ADSP operation, SMP2P version and Type-C events still need a physical EL2 measurement. [DSP overlay evidence](el1-smmu-and-gunyah.md#3-device-tree-gaps-relevant-to-el2-on-microsoftromulus15) |
| **KVM virtualization** | Unavailable at EL1 | Available at EL2 |

## 3. Summary

- **EL1** is the stable daily-driver configuration on retail Surface UEFI `175.361.235` today, with full USB4/USB3, sleep/wake, and opt-in unprotected eGPU support.
- **EL2** (or a vendor-provided EL1 runtime IOMMU interface) is required for hardware-enforced IOMMU DMA protection on external USB4 PCIe devices. The warm and cold EFI trials on `romulus15` both measured EL1 at entry. Whether another boot path can start Linux at EL2 on this laptop remains open. After a successful EL2 boot, the hardware checks would be USB-C attach events, continued internal NVMe reads under `arm-smmu-v3`, and an external PCIe transfer through a translated IOMMU domain.
