# EL1 vs. EL2 Trade-Offs on Surface Laptop 7 (`microsoft,romulus15`)

High-level conceptual overview of ARM64 exception levels on retail Snapdragon X Elite Surface hardware under Linux. This note describes architectural facts and known community trade-offs; it does not provide procedures for unsupported EL2 launch workarounds.

---

## 1. Why EL2 Matters Here

On `x1e80100`, ARM64 **EL2** (hypervisor privilege) is not only about KVM virtualization — it controls ownership of the **PCIe SMMUv3 (`0x15400000`)** and hardware **GICv3 ITS**.

- On retail Surface UEFI `175.361.235`, Qualcomm's **Gunyah** hypervisor occupies EL2 before UEFI starts, so UEFI and Linux enter at **EL1**.
- While Gunyah occupies EL2, `pcie_smmu` is closed to EL1 Linux and Gunyah's ITS emulation stalls on external PCIe hot-removal.
- The factory recovery and installation images contain `tcblaunch.exe`. With the WX 2100 enumerated, Windows Recovery reported Hyper-V root-partition privileges and a selected hypervisor IOMMU provider. The diagnostic did not trace the launch handoff or establish the Radeon functions’ individual DMA domains.

---

## 2. Known Trade-Offs (EL1 vs. EL2 on X1E / Surface Hardware)

| Capability / Subsystem | Retail EL1 (Measured on `romulus15`) | EL2 (Upstream `x1-el2.dtso` & Community Reports) |
| --- | --- | --- |
| **External USB4 PCIe DMA isolation** | Unavailable (`pcie_smmu` closed to HLOS; explicit opt-in unprotected DMA only) | Possible if Linux owns `pcie_smmu` (`0x15400000`) with external segment `0`/`1` `iommu-map` and `SIDSIZE >= 19` *(unmeasured on `romulus15`)* |
| **GICv3 ITS on external PCIe** | Broken under Gunyah on hot-unplug (hinge uses DesignWare iMSI-RX; trackpad uses INTx) | Hardware GICv3 ITS directly owned by Linux *(unmeasured on `romulus15`)* |
| **Deep system sleep** | Works (0.347 W asleep over 9.1 h; USB4 dock torn down and rebuilt on wake), but a stock install wakes by itself and only the power button wakes it: see [../hardware/everyday-status.md](../hardware/everyday-status.md) | Reported broken on Surface X1E at EL2 (`s2idle` only) |
| **Hardware video decode (`iris`)** | Available | Disabled in upstream `x1-el2.dtso` |
| **Compute DSP (`cdsp`)** | Available | Reported disabled in Surface EL2 setups |
| **ADSP & USB-C Type-C continuity** | Works cleanly | Requires keeping DSP streams off `apps_smmu` (commit `8ba94ea5c001`, not in shipped `v7.3.6` `x1-el2.dtso`); SMP2P version (`v1`/`v2`) on `romulus15` at EL2 unmeasured |
| **KVM virtualization** | Unavailable at EL1 | Available at EL2 |

## 3. Summary

- **EL1** is the stable daily-driver configuration on retail Surface UEFI `175.361.235` today, with full USB4/USB3, sleep/wake, and opt-in unprotected eGPU support.
- **EL2** (or a vendor-provided EL1 runtime IOMMU interface) is required for hardware-enforced IOMMU DMA protection on external USB4 PCIe devices. On `romulus15`, physical EL2 entry, Type-C continuity, internal NVMe survival under `arm-smmu-v3`, and external DMA isolation have **not** been physically tested yet.
