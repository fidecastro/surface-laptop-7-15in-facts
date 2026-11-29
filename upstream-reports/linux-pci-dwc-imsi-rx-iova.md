# PCI: dwc: iMSI-RX target address is unreserved in endpoint IOMMU IOVA domains

Unsent upstream bug candidate for Linux PCI / IOMMU (`linux-pci@vger.kernel.org`, `iommu@lists.linux.dev`). Verified by source audit against Linux `v7.3.6` (`drivers/pci/controller/dwc/pcie-designware-host.c` and `drivers/iommu/dma-iommu.c`). No hardware collision has been observed yet.

## Summary of the defect

When a DesignWare PCIe host controller uses its integrated MSI receiver (`pp->use_imsi_rx == true`, i.e., no `msi-map`, `msi-parent`, or custom `ops->msi_init`), `dw_pcie_msi_host_init()` selects a PCI-visible target address `pp->msi_data` and programs it into `PCIE_MSI_ADDR_LO/HI`:

1. **32-bit `cfg0_base` branch** (`pcie-designware-host.c:370–373`): sets `pp->msi_data = pp->cfg0_base` (sourced from platform `reg` `"config"`, not from host-bridge `ranges`).
2. **Above-4-GiB `cfg0_base` branch** (`pcie-designware-host.c:375–390`): allocates `pp->msi_data` via `dmam_alloc_coherent(dev, sizeof(u64), &pp->msi_data, GFP_KERNEL)` using a 32-bit coherent mask first, with a 64-bit fallback.

Per the DesignWare PCIe databook note in `dw_pcie_msi_host_init()` (r6.21a §3.10.2.3, `pcie-designware-host.c:361–368`), any incoming PCIe Memory Write TLP targeting `MSI_CTRL_ADDR` is terminated internally by the iMSI-RX module and never appears on the AXI bus.

When downstream PCI endpoints are attached to a translating IOMMU domain (`IOMMU_DOMAIN_DMA` / `IOMMU_DOMAIN_DMA_FQ`), `iommu_dma_init_domain()` calls `iova_reserve_iommu_regions()` (`drivers/iommu/dma-iommu.c:553–583`):

- `iova_reserve_pci_windows()` reserves only the host bridge's `IORESOURCE_MEM` `windows` (from `ranges`) and any gaps outside `bridge->dma_ranges`. Neither `pp->cfg0_base` nor a `dmam_alloc_coherent()` target is in `bridge->windows`.
- Neither `pcie-designware-host.c`, `arm_smmu_get_resv_regions()` (`arm-smmu-v3.c:4405–4419`), nor `viommu_get_resv_regions()` (`virtio-iommu.c:970–1001`) adds an `IOMMU_RESV_RESERVED` region for `pp->msi_data`.
- Under `iommu_dma_alloc_iova()` (`dma-iommu.c:791–801`, `2167–2168`), PCI devices with `pci_32bit_workaround` enabled allocate from the unreserved 32-bit IOVA space first (top-down from `0xffff_ffff`), even when the endpoint sets a 40-bit or 64-bit DMA mask.

Consequently, on both branches of `dw_pcie_msi_host_init()`, `pp->msi_data` can be handed out as an ordinary DMA IOVA to a downstream PCI endpoint behind an IOMMU. Any endpoint memory write to that IOVA risks being intercepted by the iMSI-RX module as a spurious MSI instead of reaching the IOMMU/system bus.

## Concrete trigger examined

On the 15-inch Snapdragon X Elite Surface Laptop 7 (`microsoft,romulus15`), the hinge-side USB4 tunnelled PCIe root (`pcie@1c28000`) uses DWC iMSI-RX (`msi0`–`msi7`, no `msi-map`/`msi-parent`) with `"config"` at `0x4_0010_0000` (> 4 GiB) and host `ranges` at `[0x4000_0000, 0x4fff_ffff]` and `[0x4_1000_0000, 0x4_ffff_ffff]`. Because the platform controller node has no `iommus` property of its own (`of_iommu_configure_dev()` does not inherit parent `iommus` or parse `iommu-map`) and no non-empty `dma-ranges`, `dmam_alloc_coherent()` uses `dma_direct` (`Zone DMA`) and can select a 32-bit physical RAM address in `[0x8080_0000, 0xffff_ffff]` — directly inside the unreserved `[0x5000_0000, 0xffff_ffff]` top-down 32-bit IOVA range of downstream endpoints.

## Evidence status

- **Source audit (Linux 7.3.6).** The candidate MSI target and the endpoint allocation range can overlap. The audited paths have no explicit reservation for this target. Other platform reservations can still exclude a particular address.
- **Not yet verified on hardware:** Runtime `pp->msi_data` value on a live protected PCIe boot, silicon-specific iMSI-RX TLP match granularity (1-DW MWr vs. wider MWr/MRd), and an observed dropped write or spurious interrupt.

## Candidate upstream fix direction

Record the active PCI-visible `pp->msi_data` target on `struct pci_host_bridge` when `pp->use_imsi_rx` is enabled in `dw_pcie_msi_host_init()`, and expose a `PAGE_SIZE`-aligned `IOMMU_RESV_RESERVED` region for it in `iommu_dma_get_resv_regions()` (`drivers/iommu/dma-iommu.c:462`), which is invoked by both `arm-smmu-v3` and `virtio-iommu` (and rounds out to `iovad->granule` in `iova_reserve_iommu_regions()`). This automatically covers cold discovery, hot-add, rebind, both 32-bit `cfg0_base` and 32/64-bit coherent allocation paths, and exposes the reservation read-only in `/sys/kernel/iommu_groups/*/reserved_regions`.
