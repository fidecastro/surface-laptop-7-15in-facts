# Retail EL1 PCIe SMMUv3 Ownership & Gunyah Findings (`Surface UEFI 175.361.235`)

Verified physical measurements, offline firmware analysis, and Device Tree checks on the 15-inch Microsoft Surface Laptop 7 (`microsoft,romulus15`, Snapdragon X Elite `X1E-80-100`) running retail Surface UEFI `175.361.235` and Linux `7.3.6`.

---

## 1. Problem Summary

On `x1e80100`, USB3 and the USB4 host routers use `apps_smmu` (`0x15000000`, Arm SMMU-500), which exposes partitioned Stage-1 context banks to EL1 Linux. By contrast, all eight PCIe segments (`0`–`7`) — including both USB4 tunnelled PCIe roots (segments `0` and `1`: stream ranges `0x00000`–`0x0ffff` and `0x10000`–`0x1ffff`) and the internal NVMe SSD (segment `6`: `0x60100`) — route to a single Arm SMMUv3 at `0x15400000` (`pcie_smmu`), as verified against the physical ACPI IORT.

Retail Surface UEFI boots Qualcomm's Gunyah hypervisor at EL2 and enters UEFI and Linux at EL1 with `pcie_smmu` reserved. Without either a runtime guest IOMMU interface from firmware/Gunyah or Linux owning `0x15400000` at EL2, Linux has no IOMMU domain to confine external USB4 PCIe devices.

---

## 2. Retail EL1 Firmware Surfaces Checked and Ruled Out

| Surface / Interface | Evidence Type | Verified Result on `Surface UEFI 175.361.235` |
| --- | --- | --- |
| **Direct UEFI EL2 entry** | Physical warm and cold EFI entry probes | `CurrentEL = EL1` on both warm restart and full cold power-on; Surface UEFI exposes no EL2 toggle. |
| **Gunyah SMCCC & native HVC paravirtual IOMMU / RM** | Physical SMCCC probes + offline hypervisor binary analysis | Both SMCCC and native HVC immediates in the retail hypervisor image stop at `0x68` / `0x6068`. None of the published Gunyah RM info-area (`0x6a`/`0x77`), virtual PCI create (`0x606C`), virtual SMMUv2 create (`0x6079`), virtio-IOMMU configure (`0x6081`), or stream bind/unbind (`0x6090`/`0x6091`) calls exist in the image. |
| **UEFI preboot PCIe SMMU SMC (`0x02001506`)** | Physical live `IS_CALL_AVAIL` + offline UEFI HAL & hypervisor disassembly | **Key trap for future researchers (details below):** `QCOM_SCM_SVC_SMMU_PROGRAM` (`0x15`) cmd `0x06` (`0x02001506`) is used by UEFI before `ExitBootServices()` and **still returns `status=0, availability=1`** to live EL1 `QCOM_SCM_INFO_IS_CALL_AVAIL` queries (while absent `0x02001501` and invalid `0x020015ff` return `availability=0`). However, in the retail hypervisor's 34-entry HLOS SMC dispatch table, `0x02001506` is **statically bound to a 3-instruction reject stub that unconditionally returns `-3`** without reading any arguments. |
| **Standard ACPI / bus guest IOMMU transports** | Physical preboot ACPI capture + live Linux sysfs | No VIOT, PRMT, PCCT, virtio-MMIO/PCI, FF-A, or TEE device present. SDEV lists only the secure camera ISP (`QCOM0CCC`). SCMI Base 2.0 discovery answers only Performance (`0x13`, v4.0) and Qualcomm extension (`0x80`, v1.0 / MEMLAT). |
| **Legacy Qualcomm IOMMU & Windows drivers** | Source & factory-package audit (928 Windows payloads) | Linux `qcom_iommu.c` targets SMMU v1/v2; Windows `qcsmmu8380` / `qciommuext8380.inf` target SMMU-500 (`0x15000000` / `0x03da0000`). Windows protects PCIe on this laptop by using Secure Launch (`tcblaunch.exe`) to replace Gunyah with Microsoft Hyper-V (`hvaa64.exe`) at EL2 and running as Hyper-V root partition (`HalpHvIommu=1`). No confirmed runtime caller of `0x02001506` was found across the inspected Windows payloads (indirect dispatch not ruled out by literal scan alone). |

### Detail on the `0x02001506` Preboot-Only Trap

Because `0x02001506` (`QCOM_SCM_SVC_SMMU_PROGRAM`, cmd `0x06`, arg descriptor `0x0022200a` = `QCOM_SCM_ARGS(10, VAL, VAL, VAL, VAL, RW, VAL, RW, VAL, RW, VAL)`) returns `availability=1` at EL1 while negative controls return `0`, it can easily be mistaken for an active EL1 SMMUv3 paravirtual API:

- **Pre-`ExitBootServices()` (UEFI HAL):** Uses `0x02001506` with `args[0]=0` (`ATTACH`), `args[0]=2` (`INVAL_ASID`), and `args[0]=4` (`ALL_S1_BYPASS` on `0x15400000` at `ExitBootServices`). `ATTACH` passes the stream ID plus two 64-byte records that start zero and receive only `STE.S1ContextPtr`, `CD.ASID`, and `CD.TTB0`. The page `TTB0` points at is built by a walker with shifts 48, 39, and 12 (a four-level 4 KiB table for a 48-bit input, corresponding to `T0SZ=16` if programmed in a CD). The HAL does not write `T0SZ`, `CD.V`, or `STE.Config`. The leaf template `0x708` is OR'd into page-table entries by that walker, not written into either 64-byte record.
- **HLOS launch & runtime (Gunyah):** `hyp_manager_handle_launch` calls `SMMUv3_Handoff_Teardown`, and the HLOS SMC dispatch table binds `0x02001506` (along with seven adjacent entries) to a 3-instruction `-3` reject stub. Thus `IS_CALL_AVAIL = 1` reflects only table presence, not post-boot usability.

---

## 3. Device Tree Gaps Relevant to EL2 on `microsoft,romulus15`

Offline checks against the `7.3.6` Surface Laptop 7 DTB and physical IORT identified two concrete DT gaps for any future EL2 boot with USB4 PCIe:

1. **DSP stream assignment split (`8ba94ea5c001`):** Both USB-C ports on `romulus15` depend on ADSP (`PMIC_RTR_ADSP_APPS` → UCSI). Shipped `v7.3.6` (and `v7.4-rc4`) `x1-el2.dtso` still assigns ADSP (`0x1000`) and CDSP (`0x0c00`) `iommus` on `apps_smmu`, which causes early SMMU faults on bootloader-started DSPs. Upstream commit `8ba94ea5c001` moves those assignments into a separate PAS overlay and selects the generic overlay for `romulus15`.
2. **Missing external USB4 PCIe requester maps:** Mainline `x1-el2.dtso` maps only internal segments `3`–`6`. Protected USB4 PCIe at EL2 requires adding segment `0` (`0x00000`–`0x0ffff`) and segment `1` (`0x10000`–`0x1ffff`) maps on `pcie_smmu` plus `external-facing` and `usb4-host-interface` on both root ports.
3. **Unmeasured physical EL2 prerequisites:** Physical `pcie_smmu` `SMMU_IDR1.SIDSIZE`, early ADSP SMP2P message version (`v1` vs. `v2`), Type-C continuity at EL2, and hardware GICv3 ITS hot-unplug behavior at EL2 remain unmeasured pending an actual EL2 boot.

---

## 4. Practical Impact and What a Supported Firmware Path Would Look Like

On this same Surface Laptop 7 running Linux `7.3.6` at EL1, USB4 host-router bring-up, USB3 tunnelling, PCIe tunnelling, DesignWare PCI MSI delivery, AMD eGPU rendering (`amdgpu`), and sustained NVIDIA CUDA compute (`R580`, 6,127 verified launches over 90 s) have all now been demonstrated on hardware. The missing piece is not Linux USB4 or PCIe driver support — it is **IOMMU DMA protection** for external PCIe devices.

Because retail Surface UEFI `175.361.235` enters Linux at EL1 with `pcie_smmu` (`0x15400000`) closed to HLOS and exposes no active runtime IOMMU interface, Linux users on this hardware currently face an unnecessary three-way trade-off:
1. Disable external USB4 PCIe devices entirely (the safe kernel default);
2. Explicitly opt into unprotected EL1 DMA for trusted devices only; or
3. Rely on unsupported EL2 boot workarounds that carry known daily-driver regressions (suspend, hardware video decode, CDSP).

From a Linux engineering standpoint, either of two standard, well-understood firmware capabilities from Microsoft and Qualcomm would resolve this cleanly without weakening Windows security or Secure Boot:
- **An optional UEFI firmware setting to boot third-party operating systems at EL2** (leaving Windows on its normal Secure Launch / Hyper-V path while allowing Linux to own `pcie_smmu` and apply strict `IOMMU_DOMAIN_DMA` isolation to external USB4 PCIe ports); or
- **A standard, documented runtime IOMMU interface exposed to EL1** (for example, ACPI VIOT / `virtio-iommu` or an active, supported SMMUv3 programming service that Linux can query and use post-`ExitBootServices()`).

Either path would immediately allow Linux to protect external USB4/Thunderbolt PCIe devices by default on Surface Snapdragon laptops using mainline kernel mechanisms.
