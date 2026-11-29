# Surface Laptop 7 15" (`microsoft,romulus15`) — Verified Linux Hardware Facts

A curated, evidence-only technical hub for the **15-inch Microsoft Surface Laptop 7** (`microsoft,romulus15`, Qualcomm Snapdragon X Elite `X1E-80-100`) running Linux.

> **Before trying an external GPU:** on retail firmware Linux has no IOMMU for devices behind the USB4 ports. Every GPU result here was obtained by explicitly trusting one PCIe function, which can then read and write all of the laptop's memory. A stock Nouveau probe of the Tesla P4 reset the laptop. See [firmware/el1-smmu-and-gunyah.md](firmware/el1-smmu-and-gunyah.md).

Every figure, register offset, interrupt number, stream ID, and benchmark in this repository comes from controlled hardware measurements or direct source/firmware verification on retail hardware. Unverified speculation, raw captures, proprietary firmware blobs, and machine-specific identifiers (serials, UIDs, hostnames) are intentionally excluded.

---

## Measured Baseline

| Component | Baseline |
| --- | --- |
| **Device** | Microsoft Surface Laptop 7 15-inch (`microsoft,romulus15`) |
| **SoC** | Qualcomm Snapdragon X Elite (`X1E-80-100`) |
| **Firmware** | Retail Surface UEFI `175.361.235` (enters UEFI & Linux at **EL1** under Gunyah) |
| **Kernel** | Linux `7.3.6` arm64 (Omarchy base + Surface USB4/PCIe series) |
| **USB4 / eGPU Dock Tested** | AOOSTAR AG03. Its USB4 router configuration ID is `8087:5786`, its Linux Thunderbolt product ID is `8087:1234`, and its Intel PCIe switch reports `8086:5786`. |
| **External GPUs Tested** | AMD Radeon Pro WX 2100 (`1002:6995` / `1002:aae0`), cooled NVIDIA Tesla P4 (`10de:1bb3`) |

---

## Companion Repositories & Software Used

- **Kernel USB4/PCIe driver series:** [`surface-laptop-7-usb4`](https://github.com/fidecastro/surface-laptop-7-usb4) — Qualcomm USB4 host router, tunnelled PCIe root complex, and 15-inch Surface Laptop 7 Device Tree patches used for these measurements (the 90-second hinge-side P4 benchmark ran with the research bench on commit `e2ea3c8`).
- **Userspace eGPU helper:** [`sl7-egpu`](https://github.com/fidecastro/sl7-egpu) (developed alongside `scripts/sl7-egpu` in the driver repository) — explicit EL1 per-function attach/detach tooling. On kernel build 27, helper `e5020e7` bound a cooled Tesla P4 to NVIDIA 580.196.11 on both ports. The hinge-side trials verified dedicated MSI and stopped on corrected PCIe errors after open. On the trackpad side, CUDA returned 4,096 verified words using shared INTA, and the helper refused detach while the CUDA context was active. [Physical helper measurements](docks/aoostar-ag03-barlow-ridge.md#physical-nvidia-helper-test)

---

## Repository Map

### Hardware & Platform
- [hardware/everyday-status.md](hardware/everyday-status.md) — What works in daily use under Linux and what does not: display, Wi-Fi, touch, cameras, audio, battery and charging, sleep, heat and fan, clock, storage, video decode and encode.
- [hardware/platform-map.md](hardware/platform-map.md) — Verified USB4 routers (`15600000.usb4`, `15700000.usb4`), `dwc3-qcom` controllers, tunnelled PCIe roots (`1c28000.pcie`, `1c20000.pcie`), PS8830 retimers, MMIO windows, DesignWare MSI SPIs, and GCC router USB PIPE clock registers.
- [hardware/acpi-iort-and-smmu.md](hardware/acpi-iort-and-smmu.md) — Physical ACPI IORT stream-ID routing (`apps_smmu` `0x15000000` vs. `pcie_smmu` `0x15400000`, segments `0`–`7`, internal NVMe `0x60100`).

### Firmware, EL1/EL2 & Protected DMA
- [firmware/el1-smmu-and-gunyah.md](firmware/el1-smmu-and-gunyah.md) — Complete audit of EL1 PCIe SMMUv3 ownership on retail Surface UEFI `175.361.235`, the `0x02001506` preboot-only trap, Gunyah HVC/SMCCC cap, EL2 Device Tree gaps, and what a clean vendor firmware path for protected DMA would look like.
- [EL1 and EL2 trade-offs](firmware/el2-tradeoffs.md) covers the boot measurements and daily use. [Owner control of EL2](firmware/el2-tradeoffs.md#owner-control-of-el2) explains what owners lose and what we ask Microsoft to provide.

### USB4, PCIe & eGPU Verification
- [usb4-pcie/bringup-findings.md](usb4-pcie/bringup-findings.md) — Hardware-verified discoveries across USB4/USB3/PCIe bring-up (router USB PIPE clock, tunnelled U2 exit stall, `dwc3-qcom` shutdown double-remove, Gunyah ITS stall, DesignWare MSI `PARF_INT_ALL_MASK`, `tunnel_stopping` teardown, and trackpad INTx hotplug deadlock).
- [usb4-pcie/gpu-benchmarks.md](usb4-pcie/gpu-benchmarks.md) — Verified hardware results: AMD WX 2100 offscreen rendering (INTx + DesignWare MSI, 0 PCIe errors) and NVIDIA Tesla P4 CUDA (7.5 GiB NVML, DesignWare MSI, **6,127 verified launches / 25,096,192 verified words over 90 s** with 0 errors during compute).

### External Dock Characterization
- [docks/aoostar-ag03-barlow-ridge.md](docks/aoostar-ag03-barlow-ridge.md) — Cross-GPU characterization of the AOOSTAR AG03 (`8086:5786`) card-facing PCIe Gen 3 → Gen 1 error storm, `LNKCTL2` target shift, four-class AER taxonomy, AMD `PP_PCIE_DPM_MASK` A/B, and practical owner guidance.

### Upstream Kernel Reports
- [upstream-reports/README.md](upstream-reports/README.md) — Index of upstream Linux kernel patches and bug reports (Nouveau headless GP104 POST & VRAM underflow, DWC iMSI-RX IOVA overlap, `dwc3-qcom` shutdown, plus sent `linux-pci` and `linux-usb` patches).

---

## Verification & Inclusion Policy

1. **Evidence over inference:** Every claim distinguishes directly measured hardware behavior from source audits and open questions.
2. **Privacy & redistribution hygiene:** No serial numbers, router/device UIDs, UUIDs, hostnames, local workstation paths, raw logs, Windows firmware, or proprietary binaries.
3. **Clear attribution:** Built on upstream Linux work by `birkskyum/yoga-slim7x-usb4`, Jim Martin's Glymur USB4 stack in `omacom/omarchy-pkgs`, Konrad Dybcio's Hamoa USB4 PHY series, and the broader `linux-arm-msm` community.

---

## License

All documentation and measurement tables in this repository are licensed under [CC-BY-4.0](LICENSE). Short excerpts of Linux kernel source quoted in the reports remain under the kernel's GPL-2.0 licence.

Nothing here was tested on the 13.8-inch model (`microsoft,romulus13`), which differs at least in its touchscreen.
