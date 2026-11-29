# Hardware Platform Map — Surface Laptop 7 15" (`microsoft,romulus15`)

Verified hardware addresses, clocks, retimers, PCIe segments, MMIO windows, and interrupt assignments for the 15-inch Microsoft Surface Laptop 7 (`microsoft,romulus15`, Snapdragon X Elite `X1E-80-100`, retail Surface UEFI `175.361.235`) measured under Linux `7.3.6`.

---

## 1. USB4 / USB-C Port Topology

| Property | Hinge-side USB-C port (Router 0) | Trackpad-side USB-C port (Router 1) |
| --- | --- | --- |
| **USB4 host router MMIO** | `15600000.usb4` | `15700000.usb4` |
| **USB4 router configuration ID (ROUTER_CS_0)** | `05c6:0938` | `05c6:0938` |
| **Host router identity in sysfs** | vendor `0x328`, "Qualcomm Technologies, Inc. / Snapdragon 01A", generation 4 | Same |
| **Native USB3 controller (`dwc3-qcom`)** | `a600000.usb` | `a800000.usb` |
| **Tunnelled PCIe root complex** | `1c28000.pcie` (`17cb:0111`) | `1c20000.pcie` (`17cb:0111`) |
| **Linux PCI segment (`linux,pci-domain`)** | `0000` (segment 0) | `0001` (segment 1) |
| **Type-C retimer** | Parade PS8830 (`0x1da0:0x8830`) | Parade PS8830 (`0x1da0:0x8830`) |
| **USB4 host-router adapters** | 1 (NHI), 2 & 3 (lane), 4 (PCIe), 5 (USB3), 6 & 7 (DP) | Same |
| **Negotiated USB4 dock rate (AG03)** | 2 lanes × 20 Gb/s bonded (40 Gb/s) | 2 lanes × 20 Gb/s bonded (40 Gb/s) |
| **Type-C PD / UCSI dependency** | ADSP (`PMIC_RTR_ADSP_APPS` → UCSI) | ADSP (`PMIC_RTR_ADSP_APPS` → UCSI) |

Both host routers returned `0x093805c6` in the first word of router configuration space. The low 16 bits contain the vendor ID and the high 16 bits contain the device ID. The Linux Thunderbolt `vendor` and `device` attributes report the product identity from the router’s device ROM. The observed host sysfs entry exposed a vendor but no numeric `device` attribute. The same distinction applies to the dock. [AG03 measurements](../docks/aoostar-ag03-barlow-ridge.md)

---

## 2. Tunnelled PCIe Root Complexes (`qcom,x1e80100-pcie-usb4`)

### MMIO Windows & Capabilities (Verified on Hardware)

| Property | Hinge-side (`1c28000.pcie`, seg `0000`) | Trackpad-side (`1c20000.pcie`, seg `0001`) |
| --- | --- | --- |
| **32-bit non-prefetchable MEM window** | `0x4000_0000` (256 MiB: `0x1000_0000`) | `0x5000_0000` (256 MiB: `0x1000_0000`) |
| **64-bit prefetchable MEM window** | `0x4_1000_0000` (3.75 GiB: `0xf000_0000`) | `0x5_1000_0000` (3.75 GiB: `0xf000_0000`) |
| **I/O window** | None | None |
| **Cache coherency** | `dma-coherent` | `dma-coherent` |
| **DBI link tuning (verified training)** | Ack/Nak modifier `0x04`, filter mask `0x0404`, L1 refused | Ack/Nak modifier `0x04`, filter mask `0x0404`, L1 refused |
| **Link-down (`global`) interrupt** | GIC SPI `167` | Unknown (not mapped; link loss handled at router teardown) |
| **Endpoint MSI at EL1** | DesignWare integrated MSI receiver (`msi0`–`msi7` = GIC SPIs `655, 657, 664, 668, 348, 349, 351, 702`); requires `PARF_INT_ALL_MSI_DEV_0_7` (`GENMASK(30, 23)`) in `PARF_INT_ALL_MASK` (`0x22c`) | Unknown at EL1; runs on legacy INTx (`native_pcie_hotplug = 0`) |
| **GICv3 ITS `msi-map` at EL1** | **Do not enable at EL1** — hot-unplug stalls Gunyah's ITS command queue | **Do not enable at EL1** — same |

*Note on training:* On both ports, the tunnelled root complex reports no card / `LTSSM 0x100` on its first link-train attempt and trains cleanly on the glue retry every time.

---

## 3. Router USB PIPE Clock Registers (GCC)

Activating a USB3 tunnel without voting for the router-side USB PIPE clock (`GCC_USB4_0_PHY_USB_PIPE_CLK` / `GCC_USB4_1_PHY_USB_PIPE_CLK`) resets the laptop ~50 ms after enabling host adapter 5. Both ports exhibit identical register state transitions:

| Register | Hinge-side (Router 0) | Trackpad-side (Router 1) |
| --- | --- | --- |
| PIPE clock selector | GCC `0x39070` | GCC `0xa1070` |
| Native PHY PIPE branch | GCC `0x39068` | GCC `0xa1068` |
| Router USB PIPE branch | GCC `0x9f0a4` | GCC `0x2b0a4` |

| Session Point | Selector | Native Branch | Router Branch |
| --- | --- | --- | --- |
| Native USB, before dock | `0` | `0x1` | `0x80000000` |
| Router up, USB controller unbound | `0` | `0x1` | `0x80000000` |
| USB controller bound (unvoted) | `0` | `0x1` | `0x0` *(looks active, enable bit still clear!)* |
| Router USB PIPE clock voted | `0` | `0x1` | `0x1` |
| Native USB, after teardown | `0` | `0x1` | `0x80000000` |
