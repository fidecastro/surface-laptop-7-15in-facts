# Verified eGPU & Compute Measurements (`microsoft,romulus15`)

Summary of controlled hardware runs on the 15-inch Surface Laptop 7 (`X1E-80-100`, Linux `7.3.6-6-omarchy-sl7usb4`, retail Surface UEFI `175.361.235`) at **EL1 with explicit per-function unprotected DMA opt-in**.

All graphics and compute runs verified host integrity afterward (clean return to endpoint hold with bus mastering off, dock deauthorization, PCI tree retirement, tunnel GDSCs powered off, internal NVMe read match, and internal Adreno 64/64 pixel control).

---

## 1. Capabilities Matrix (Verified on Hardware)

| Capability | Hinge-side (`0000`, `1c28000.pcie`) | Trackpad-side (`0001`, `1c20000.pcie`) |
| --- | --- | --- |
| Plain-plug USB3 tunnel + GbE traffic after idle | **Pass** | **Pass** |
| PCIe + USB3 tunnels together & clean unplug | **Pass** | **Pass** |
| System sleep/wake with dock attached | **Pass** | **Pass** |
| Dock-attached system reboot (`surface-laptop-7-usb4` commit `e2ea3c8`+) | **Pass** | — |
| Clean deauthorization (`tunnel_stopping`, 0 `CmpltTO`) | **Pass** (`e2ea3c8`) | **Pass** |
| AMD WX 2100 HD Audio bidirectional CORB/RIRB DMA | **Pass** (`codec 0x1002aa01`, INTx) | — |
| AMD WX 2100 offscreen OpenGL/Mesa render (INTx) | **Pass** (64/64 pixels, 0 PCIe errors with DPM off) | Not yet run |
| AMD WX 2100 offscreen render (**DesignWare MSI**) | **Pass** (64/64 pixels, 41 MSIs, 0 PCIe errors) | N/A (INTx-only at EL1) |
| NVIDIA Tesla P4 (cooled, R580 `580.196.11` arm64) **DesignWare MSI** + last close returned | **Pass** (254–277 ms close with correctable replay errors) | Not yet run |
| NVIDIA Tesla P4 **NVML VRAM & CUDA round trip** | **Pass** (7.5 GiB total reported by NVML, 4,096/4,096 words verified) | Not yet run |
| NVIDIA Tesla P4 **90-second sustained CUDA soak** | **Pass** (6,127 launches, 25,096,192/25,096,192 words, 0 errors during CUDA) | Not yet run |
| Hardware-enforced IOMMU DMA protection at EL1 | **Unavailable** (see [../firmware/el1-smmu-and-gunyah.md](../firmware/el1-smmu-and-gunyah.md)) | **Unavailable** |

---

## 2. AMD Radeon Pro WX 2100 (`1002:6995`, Polaris 12, `amdgpu`)

| Measurement | INTx + PCIe DPM Off (`0xfff7bffb`, ×2 runs) | DesignWare MSI + PCIe DPM Off (`0xfff7bffb`) |
| --- | --- | --- |
| **Driver / Userspace** | Stock `amdgpu` + Mesa `radeonsi` (2 GiB VRAM, 256 MiB BAR0) | Same |
| **IRQ delivery** | Legacy INTx | Edge-triggered DesignWare PCI MSI (`amdgpu`), **41 handler entries** (20 during 5.17 ms draw-to-readback); root GICv3 IRQ delta `0` |
| **Pixel verification** | **64 / 64** RGBA pixels matched (both runs) | **64 / 64** RGBA pixels matched |
| **Card-facing PCIe slot** | **Gen 3 ×4** in **678 / 678** paired samples | **Gen 3 ×4** in **339 / 339** paired samples |
| **PCIe / AER errors (5 functions)** | **0** new errors | **0** new errors |
| **Sibling audio function (`1002:aae0`)** | Stayed held, bus mastering off | Stayed held, bus mastering off |

---

## 3. NVIDIA Tesla P4 (`10de:1bb3`, Pascal GP104, actively cooled, R580 `580.196.11` arm64)

| Measurement | Single CUDA Round Trip | 90-Second Repeated CUDA Soak |
| --- | --- | --- |
| **Driver & IRQ mode** | Unmodified R580 `580.196.11` arm64 + UVM; dedicated DesignWare MSI (`EnableMSI=1`, `trusted_msi=Y`) | Same |
| **NVML / CUDA memory** | `8,053,063,680` bytes total (**7.5 GiB**), `7,968,522,240` bytes free at the sample | **7.5 GiB** reported |
| **Post-open admission gate** | 23 paired Gen 3 ×4 samples over `508.6 ms` (0 new errors on all 4 path functions) | 23 paired Gen 3 ×4 samples over `509.7 ms` (0 new errors on all 4 path functions) |
| **CUDA workload** | 1 SM 6.1 kernel launch, 4,096 32-bit words (16 KiB each way) | **6,127** consecutive uploads, launches, syncs, and downloads over **90.010 s** (unique seed per launch; **95.73 MiB** transferred each way) |
| **CPU verification** | **4,096 / 4,096** words matched | **25,096,192 / 25,096,192** words matched |
| **PCIe link during compute** | **Gen 3 ×4** on **58 / 58** samples (856 ms); **0 new errors** (P4 flat at `708`) | **Gen 3 ×4** on **28,329 / 28,329** paired samples (90.221 s); **0 new errors** on all 4 path functions (P4 flat at `719`, root flat at `847`) |
| **MSI deliveries** | 7 at open return → **37** by last close | 3 at open return → **214** by last close |
| **NVIDIA Xid errors** | **0** | **0** |
| **Last close (`close(/dev/nvidia0)`)** | Returned in **254 ms** with root AER enabled | Returned in **277 ms** with root AER enabled |
| **Open / close link caveat** | Gen 1 ×4 replay dip during open (~428 ms) and close/cleanup (final P4 correctables `24,430`; 0 fatal/nonfatal) | Gen 1 ×4 replay dip during open and close/cleanup (final P4 correctables `21,828`; 0 fatal/nonfatal). Cleared completely by AG03 power cycle |

*See [../docks/aoostar-ag03-barlow-ridge.md](../docks/aoostar-ag03-barlow-ridge.md) for the full cross-GPU analysis of the AG03 Gen 3 → Gen 1 open/close behavior.*
