# EL1 vs. EL2 Trade-Offs on Surface Laptop 7 (`microsoft,romulus15`)

High-level conceptual overview of ARM64 exception levels on retail Snapdragon X Elite Surface hardware under Linux. This note describes architectural facts and known community trade-offs; it does not provide procedures for unsupported EL2 launch workarounds.

---

## 1. Why EL2 Matters Here

On `x1e80100`, ARM64 **EL2** (hypervisor privilege) is not only about KVM virtualization — it controls ownership of the **PCIe SMMUv3 (`0x15400000`)** and hardware **GICv3 ITS**.

- On the 15-inch Surface with retail UEFI `175.361.235`, the EFI trial measured EL1 on entry after both a warm restart and a cold start. It returned to the boot manager before Linux started. The device-tree overlay describes hardware for a kernel that has already entered at EL2. It cannot change the entry level.
- While Gunyah occupies EL2, `pcie_smmu` is closed to EL1 Linux and Gunyah's ITS emulation stalls on external PCIe hot-removal.
- The factory recovery and installation images contain `tcblaunch.exe`. With the WX 2100 enumerated, Windows Recovery reported Hyper-V root-partition privileges and a selected hypervisor IOMMU provider. The diagnostic did not trace the launch handoff or establish the Radeon functions’ individual DMA domains.

### Owner control of EL2

**Microsoft does owners of the 15-inch Surface Laptop 7 a disservice by offering no documented, supported way to choose a Linux EL2 boot on the retail firmware we tested.** Owners lose the use of KVM on the normal Linux boot. The cost also shows up at the dock. Our Radeon rendered and our Tesla P4 ran CUDA, but both required the owner to trust the card with unrestricted DMA access to system memory. We ask Microsoft to provide an owner-selectable EL2 handoff and document how Linux can take ownership of the PCIe IOMMU while keeping internal storage usable. [Microsoft’s Surface UEFI settings](https://learn.microsoft.com/en-us/surface/manage-surface-uefi-settings) · [Measured eGPU results and DMA protection requirements](el1-smmu-and-gunyah.md#4-what-remains-to-establish-protected-external-dma)

#### What the Secure Launch workaround exploits

On these Qualcomm systems, Gunyah normally holds EL2. Windows Secure Launch can replace it with the Windows hypervisor through a Microsoft-signed launch component, `tcblaunch.exe`. The weakness is in how older versions handle a failed launch. The component can relinquish control while hypervisor privilege is still reachable by code outside the signed component. Nikita Travkin’s `slbounce` uses that gap to let Linux start at EL2. [Travkin’s account to the Linux kernel mailing list](https://lkml.iu.edu/hypermail/linux/kernel/2505.0/02648.html) · [Microsoft’s description of the intended Secure Launch trust boundary](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-system-guard/how-hardware-based-root-of-trust-helps-protect-windows)

TrenchBoot independently observed a minimal Linux kernel report EL2 on a Lenovo ThinkPad X13s Gen 1 and published its findings. On our 15-inch Surface, the warm and cold probes only measured the ordinary EFI entry. We have no hardware result for `slbounce` or protected external GPU DMA via that route. [TrenchBoot’s Qualcomm Secure Launch study](https://trenchboot.org/blueprints/Qualcomm_DRTM/)

We retain this as a research lead and exclude exploit-based activation from physical testing. A documented EL2 handoff for this model would reopen the boot trial. A firmware service giving EL1 Linux a translated IOMMU domain for the external GPU would separately let us test protected DMA.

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
