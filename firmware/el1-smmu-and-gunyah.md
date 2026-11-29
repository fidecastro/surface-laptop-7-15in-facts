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
| **Legacy Qualcomm IOMMU & Windows drivers** | Source & factory-package audit (928 Windows payloads) | Linux `qcom_iommu.c` targets SMMU v1/v2; Windows `qcsmmu8380` / `qciommuext8380.inf` target SMMU-500 (`0x15000000` / `0x03da0000`). With the Radeon enumerated, Windows Recovery reported a Hyper-V root partition and a selected hypervisor IOMMU provider (`HalpHvIommu=1`). The domain of each Radeon function and the boot-time EL2 transition remain unmeasured. No confirmed runtime caller of `0x02001506` was found across the inspected Windows payloads (indirect dispatch not ruled out by literal scan alone). |

### Detail on the `0x02001506` Preboot-Only Trap

Because `0x02001506` (`QCOM_SCM_SVC_SMMU_PROGRAM`, cmd `0x06`, arg descriptor `0x0022200a` = `QCOM_SCM_ARGS(10, VAL, VAL, VAL, VAL, RW, VAL, RW, VAL, RW, VAL)`) returns `availability=1` at EL1 while negative controls return `0`, it can easily be mistaken for an active EL1 SMMUv3 paravirtual API:

- **Pre-`ExitBootServices()` (UEFI HAL):** Uses `0x02001506` with `args[0]=0` (`ATTACH`), `args[0]=2` (`INVAL_ASID`), and `args[0]=4` (`ALL_S1_BYPASS` on `0x15400000` at `ExitBootServices`). `ATTACH` passes the stream ID plus two 64-byte records that start zero and receive only `STE.S1ContextPtr`, `CD.ASID`, and `CD.TTB0`. The page `TTB0` points at is built by a walker with shifts 48, 39, and 12 (a four-level 4 KiB table for a 48-bit input, corresponding to `T0SZ=16` if programmed in a CD). The HAL does not write `T0SZ`, `CD.V`, or `STE.Config`. The leaf template `0x708` is OR'd into page-table entries by that walker, not written into either 64-byte record.
- **HLOS launch & runtime (Gunyah):** `hyp_manager_handle_launch` calls `SMMUv3_Handoff_Teardown`, and the HLOS SMC dispatch table binds `0x02001506` (along with seven adjacent entries) to a 3-instruction `-3` reject stub. Thus `IS_CALL_AVAIL = 1` reflects only table presence, not post-boot usability.

---

## 3. Device Tree Gaps Relevant to EL2 on `microsoft,romulus15`

Offline checks against the `7.3.6` Surface Laptop 7 DTB and physical IORT identified two concrete DT gaps for any future EL2 boot with USB4 PCIe:

1. Both Surface USB-C ports depend on the audio DSP through PMIC UCSI. The 7.3.6 and 7.4-rc4 EL2 overlays assign ADSP stream `0x1000` and CDSP stream `0x0c00` to `apps_smmu`. The upstream author describes an early SMMU fault when the DSPs are already running and lists the Yoga Slim 7x and ThinkPad T14s Gen 6 among the systems tested. Qualcomm-tree commit `8ba94ea5c001` moves those assignments into the PAS-specific overlay. Our Surface device-tree check rejected the old assignments and accepted the generic overlay with the external PCIe maps supplied, using EL2 as a simulated input. Physical DSP startup at EL2 remains unmeasured on `romulus15`. [Author’s test report](https://lkml.iu.edu/2609.1/16988.html) · [Maintainer’s acceptance](https://lists.openwall.net/linux-kernel/2026/11/08/1317)
2. **Missing external USB4 PCIe requester maps:** Mainline `x1-el2.dtso` maps only internal segments `3`–`6`. Protected USB4 PCIe at EL2 requires adding segment `0` (`0x00000`–`0x0ffff`) and segment `1` (`0x10000`–`0x1ffff`) maps on `pcie_smmu` plus `external-facing` and `usb4-host-interface` on both root ports.
3. **Unmeasured physical EL2 prerequisites:** Physical `pcie_smmu` `SMMU_IDR1.SIDSIZE`, early ADSP SMP2P message version (`v1` vs. `v2`), Type-C continuity at EL2, and hardware GICv3 ITS hot-unplug behavior at EL2 remain unmeasured pending an actual EL2 boot.

---

## 4. What remains to establish protected external DMA

On retail EL1 Linux the tested driver kept external PCIe functions held by default. Explicitly trusting one function permitted unprotected audio DMA, Radeon rendering or NVIDIA CUDA. The internal NVMe controller remained in use throughout those tests.

A supported EL2 handoff or a firmware-provided IOMMU service for EL1 are possible routes to protection. Either would still need a Linux provider covering the external requester IDs, a verified translated domain for each external function, and continued operation of internal storage. These remain open hardware tests.
