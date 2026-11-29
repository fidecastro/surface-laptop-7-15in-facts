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

| PCIe Segment | Role on `microsoft,romulus15` | Stream-ID Range on `pcie_smmu` | Example stream IDs calculated from the firmware mapping |
| --- | --- | --- | --- |
| Segment `0` (`0000`) | Hinge-side USB4 tunnelled PCIe root (`1c28000.pcie`) | `0x00000` – `0x0ffff` | `0x00300`, `0x00301` (eGPU endpoint functions behind AG03 switch) |
| Segment `1` (`0001`) | Trackpad-side USB4 tunnelled PCIe root (`1c20000.pcie`) | `0x10000` – `0x1ffff` | `0x10300`, `0x10301` (eGPU endpoint functions behind AG03 switch) |
| Segment `3` (`0003`) | Internal: microSD reader (Realtek RTS5261, `10ec:5261`) | `0x30000` – `0x3ffff` | — |
| Segment `4` (`0004`) | Internal: Wi-Fi (WCN7850, `17cb:1107`) | `0x40000` – `0x4ffff` | — |
| Segment `5` | No device enumerates on this laptop | `0x50000` – `0x5ffff` | — |
| Segment `6` (`0006`) | Internal NVMe SSD (`pcie6a`, `15b7:5015` on the unit measured) | `0x60000` – `0x6ffff` | `0x60100` (internal NVMe namespace controller) |

Segments `2` and `7` have ranges in the IORT; Linux enumerates no controller on them on this laptop.

### Key Implication for Protected DMA

The captured, checksum-valid IORT contains eight PCI root-complex nodes. Each maps requester IDs `0x0000` through `0xffff` to the same SMMUv3 at `0x15400000`, with a stream-ID base of `segment × 0x10000`. The table describes routing. Determining whether a particular endpoint has a translated DMA domain requires a separate observation.

- At **EL1**, Linux cannot program `0x15400000` directly and has no active firmware IOMMU interface (see [../firmware/el1-smmu-and-gunyah.md](../firmware/el1-smmu-and-gunyah.md)).
- Preserving these firmware stream IDs under a native Linux driver requires coverage of at least 19 SID bits to reach NVMe at `0x60100`. Linux 7.3.6 supports linear and two-level stream tables. The physical SMMU’s ID width, supported table format and usable table capacity remain unmeasured.
- Mainline `x1-el2.dtso` maps only internal segments `3`–`6`; protected external USB4 PCIe at EL2 additionally requires:
  - `iommu-map = <0x0 &pcie_smmu 0x00000 0x10000>` on `1c28000.pcie` (segment `0`) and `<0x0 &pcie_smmu 0x10000 0x10000>` on `1c20000.pcie` (segment `1`), and
  - `external-facing` + `usb4-host-interface` on both tunnelled root ports to describe the external topology. Protected operation also requires a functioning IOMMU provider and a verified translated domain for each external requester.
