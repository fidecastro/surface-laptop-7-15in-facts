# ACPI IORT & SMMU Stream-ID Map (`microsoft,romulus15`)

Verified from the physical ACPI IORT table on retail Surface UEFI `175.361.235` and cross-checked against the `x1e80100` Device Tree.

---

## 1. Two Distinct SMMUs on `x1e80100`

| SMMU | Base Address | Architecture | EL1 Linux Ownership | Devices Routed Here |
| --- | --- | --- | --- | --- |
| **`apps_smmu`** | `0x15000000` | Arm SMMU-500 (v2) | Partitioned Stage-1 context banks accessible at EL1 | USB3 (`dwc3-qcom`), USB4 host routers (`15600000.usb4`, `15700000.usb4`), display/DSP/platform masters |
| **`pcie_smmu`** | `0x15400000` | Arm SMMUv3 | **Reserved by Gunyah at EL2**; closed to HLOS at EL1 | **All eight PCIe segments (`0`–`7`)** — both external USB4 tunnelled PCIe roots and internal NVMe/Wi-Fi |

---

## 2. PCIe Segment Stream-ID Routing (Physical ACPI IORT → `pcie_smmu` `0x15400000`)

| PCIe Segment | Role on `microsoft,romulus15` | Stream-ID Range on `pcie_smmu` | Observed Example Stream IDs |
| --- | --- | --- | --- |
| Segment `0` (`0000`) | Hinge-side USB4 tunnelled PCIe root (`1c28000.pcie`) | `0x00000` – `0x0ffff` | `0x00300`, `0x00301` (eGPU endpoint functions behind AG03 switch) |
| Segment `1` (`0001`) | Trackpad-side USB4 tunnelled PCIe root (`1c20000.pcie`) | `0x10000` – `0x1ffff` | `0x10300`, `0x10301` (eGPU endpoint functions behind AG03 switch) |
| Segment `3` (`0003`) | Internal: microSD reader (Realtek RTS5261, `10ec:5261`) | `0x30000` – `0x3ffff` | — |
| Segment `4` (`0004`) | Internal: Wi-Fi (WCN7850, `17cb:1107`) | `0x40000` – `0x4ffff` | — |
| Segment `5` | No device enumerates on this laptop | `0x50000` – `0x5ffff` | — |
| Segment `6` (`0006`) | Internal NVMe SSD (`pcie6a`, `15b7:5015` on the unit measured) | `0x60000` – `0x6ffff` | `0x60100` (internal NVMe namespace controller) |

Segments `2` and `7` have ranges in the IORT; Linux enumerates no controller on them on this laptop.

### Key Implication for Protected DMA

Because all eight PCIe segments share a single non-secure Stream Table on `pcie_smmu` (`0x15400000`):
- At **EL1**, Linux cannot program `0x15400000` directly and has no active firmware IOMMU interface (see [../firmware/el1-smmu-and-gunyah.md](../firmware/el1-smmu-and-gunyah.md)).
- At **EL2**, Linux owning `0x15400000` must cover both external USB4 segments (`0x00000`–`0x1ffff`) **and** internal NVMe (`0x60100`), requiring silicon `SMMU_IDR1.SIDSIZE >= 19` bits and 2-level Stream Table support (`SMMU_IDR0.ST_LEVEL`) — both still unmeasured physically pending a real EL2 boot.
- Mainline `x1-el2.dtso` maps only internal segments `3`–`6`; protected external USB4 PCIe at EL2 additionally requires:
  - `iommu-map = <0x0 &pcie_smmu 0x00000 0x10000>` on `1c28000.pcie` (segment `0`) and `<0x0 &pcie_smmu 0x10000 0x10000>` on `1c20000.pcie` (segment `1`), and
  - `external-facing` + `usb4-host-interface` on both tunnelled root ports so Linux assigns strict `IOMMU_DOMAIN_DMA` domains instead of identity domains.
