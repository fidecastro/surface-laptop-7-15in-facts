# Upstream Linux Kernel Reports & Status

Index of upstream Linux kernel bug reports, patches, and community technical notes originating from Surface Laptop 7 (`microsoft,romulus15`) USB4 / PCIe bring-up. Statuses below are recorded as of **2026-11-29**.

| Finding | Target Subsystem / List | Status | Verified Against |
| --- | --- | --- | --- |
| **DesignWare PCIe ECAM fails with exactly two buses** | Linux PCI (`linux-pci`) | Sent `2026-11-26` (patch) · awaiting replies | `v7.3`, `v7.3.6`, `v7.4-rc4`, mainline `4dce97c6c265` |
| **`dwc3-qcom` loses DP/DM wake IRQs after rebind** | Linux USB (`linux-usb`) | v3 sent inline `2026-11-27` (on lore) · awaiting replies | `v7.3-75`, mainline `9437ee8b6cf6`, Omarchy `7.3.6-5` |
| [Nouveau headless un-POSTed GP104 skips DEVINIT and wraps VRAM heap](nouveau-gp104-headless-post.md) | Linux DRM / Nouveau (`dri-devel`, `nouveau`) | Sent `2026-11-29`, corrected the same day: issue 1 is already changed in mainline, issue 2 stands · awaiting replies | NVIDIA Tesla P4 (`10de:1bb3`), Linux `v7.3.6` arm64 |
| [DesignWare PCIe iMSI-RX target unreserved in endpoint IOMMU IOVA domains](linux-pci-dwc-imsi-rx-iova.md) | Linux PCI / IOMMU (`linux-pci`, `iommu`) | Sent `2026-11-29` · awaiting replies | Linux `v7.3.6` (`pcie-designware-host.c`, `dma-iommu.c`) |
| [`dwc3-qcom` `.shutdown = dwc3_qcom_remove` double-remove panic on guest unbind](dwc3-qcom-shutdown.md) | Linux USB (`linux-usb`, `linux-arm-msm`) | Sent `2026-11-29` (worked around in USB4 host driver) · awaiting replies | Surface Laptop 7 15", Linux `v7.3.6` |
| [X1E80100 USB4 bring-up & retail EL1 PCIe SMMUv3 findings](../usb4-pcie/bringup-findings.md) | `linux-arm-msm`, `linux-usb` / X1E Linux community | Sent `2026-11-29` (plus posted to `yoga-slim7x-usb4`, `omacom/omarchy`, `linux-surface`) | `microsoft,romulus15`, Surface UEFI `175.361.235`, Linux `v7.3.6` |
| [AOOSTAR AG03 (Barlow Ridge `8086:5786`) card-facing Gen 3 → Gen 1 link error storm](../docks/aoostar-ag03-barlow-ridge.md) | `eGPU.io` / Linux eGPU community | Published here · ready for forum post | AOOSTAR AG03, AMD WX 2100, NVIDIA Tesla P4, Linux `v7.3.6` |

*Additional hardware observations documented in [../usb4-pcie/bringup-findings.md](../usb4-pcie/bringup-findings.md): Gunyah GICv3 ITS stall on hot-unplug, `X1E80100` tunnelled USB3 U2 exit stall, and INTx `pciehp` / bandwidth-notification self-deadlock.*
