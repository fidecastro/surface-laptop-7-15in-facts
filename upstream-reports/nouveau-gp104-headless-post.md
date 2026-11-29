# Nouveau: Headless un-POSTed GP104 skips DEVINIT (`nvkm_devinit_disable` returns 0) and wraps VRAM heap in `gp102_ram_new()`

Draft upstream bug report for `nouveau@lists.freedesktop.org` and `dri-devel@lists.freedesktop.org`.
Verified against Linux `v7.3.6` (arm64) on a cooled headless NVIDIA Tesla P4 (`GP104`, PCI `10de:1bb3`) attached behind a USB4 PCIe tunnel on a Snapdragon X Elite laptop (no x86 BIOS / UEFI GOP POST).

> **Mainline status (checked 2026-11-29 at `4f069ab1e`):** issue 1 below is already changed in mainline. There, `gf100_devinit_preinit()` no longer tests the return value of `nvkm_devinit_disable()`; it tests `device->disp`. The analysis below describes Linux `v7.3.6`, where the old test is still present, and the `7.3.y` series does not have the change. The mainline version has not been tested on this card. Issue 2 (`gp102_ram_new()`) is unchanged in mainline. A correction saying this was sent to the list on 2026-11-29.

---

## Summary

Two separate defects in `drivers/gpu/drm/nouveau/nvkm/` interact badly when probing an un-POSTed, display-less Pascal (`GP104`) GPU on a non-x86 host:

1. **`nvkm_devinit_disable()` unconditionally returns `0` (`nvkm/subdev/devinit/base.c:50-57`), defeating `gf100_devinit_preinit()`'s display-disabled guard (`nvkm/subdev/devinit/gf100.c:109-121`).**
   On a headless Tesla P4 whose display engine is fused off (`BAR0+0x021c04` bit 0 set) and whose DEVINIT POST marker is clear (`BAR0+0x02240c` bit 1 clear), `gf100_devinit_preinit()` still executes the VGA CRTC fallback (`nvkm_rdvgac(device, 0, 0x00)`), reads `0x13` from the absent display block, and flips `base->post` to `false`. Nouveau then skips VBIOS DEVINIT, leaving GDDR5 uninitialized and `BAR0+0x100ce0` reading `0` (`fb: 0 MiB GDDR5`).
2. **`gp102_ram_new()` (`nvkm/subdev/fb/ramgp102.c:12-30`) performs an unchecked unsigned subtraction when VRAM size is `< 1.25 MiB`.**
   When `gp102_fb_vidmem_size()` returns `0` (or anything below `rsvd_head + rsvd_tail = 256 KiB + 1 MiB`), `nvkm_mm_init()` accepts the zero-length initial heap, and the replacement heap call passes `(size - rsvd_head - rsvd_tail) >> NVKM_RAM_MM_SHIFT`, wrapping an unsigned 64-bit value before page conversion.

---

## Hardware Evidence (`v7.3.6`, arm64, Tesla P4 `10de:1bb3`)

### 1. Driverless BAR0 baseline (card in D0, unbound, bus mastering off, zero PCIe/AER errors)

| GP104 BAR0 offset | Readback | Meaning in `v7.3.6` Nouveau source |
| --- | --- | --- |
| `0x000000` | `0x134000a1` (repeated) | Valid GP104 boot ID; BAR0 MMIO path clean. |
| `0x02240c` | `0x00000000` | Bit 1 clear → un-POSTed (`gf100_devinit_preinit()` sets `base->post = true`). |
| `0x021c04` | `0x00000001` | Bit 0 set → display engine disabled by fuse (`gm107_devinit_disable()`). |
| `0x100ce0` | `0x00000000` | `gp102_fb_vidmem_size()` decodes `0` bytes before initialization. |

*(On the same card and slot, NVIDIA R580.196.11 initialized the P4 and NVML reported 7.5 GiB total VRAM. The host verified 6,127 CUDA transforms using one repeatedly reused 16 KiB allocation. This verified data transfer for that workload. Full-capacity VRAM integrity remains untested.)*

### 2. Stock Nouveau probe observation

Binding stock `nouveau.ko` identified GP104, read VBIOS, logged `pmu: firmware unavailable` (expected on `GP104`, where `gp102_pmu_fwif[]` selects `gm200_pmu_nofw` and returns `0`), and logged `fb: 0 MiB GDDR5`. The host reset during probe before any draw; neither `pstore` nor the previous journal captured a faulting instruction, so we cannot attribute the reset itself solely to the `gp102_ram_new()` wrap.

### 3. Isolated decision-only Nouveau diagnostic on hardware

A minimal diagnostic module running only stock `GP104` `devinit` construction (`gf100_devinit_preinit()` + `gm107_devinit_disable()` + indexed VGA reads, returning before VGA unlock, firmware upload, FB init, or bus mastering) recorded the exact stock decision on the P4:

| Input / Decision | Observed Value |
| --- | --- |
| `BAR0+0x02240c` bit 1 (POST marker) | `0` (`base->post` starts `true`) |
| `nvkm_devinit_disable()` disable fuses (`0x021c00`, `0x021c04`) | `0x0`, `0x1` (calls `nvkm_subdev_disable(DISP, 0)`) |
| Return value of `nvkm_devinit_disable()` | `0` (always returns `0`) |
| `nvkm_rdvgac(device, 0, 0x00)` (`CR00`) | `0x13` (non-zero; `CR1A` short-circuited) |
| Final `base->post` decision | **`false`** (DEVINIT skipped) |

---

## Source Analysis & Suggested Fixes

### Issue 1 — `nvkm_devinit_disable()` always returns `0`

In `drivers/gpu/drm/nouveau/nvkm/subdev/devinit/base.c`:
```c
u64
nvkm_devinit_disable(struct nvkm_devinit *init)
{
	if (init && init->func->disable)
		init->func->disable(init);

	return 0;
}
```
Meanwhile `gf100_devinit_preinit()` (`drivers/gpu/drm/nouveau/nvkm/subdev/devinit/gf100.c:109-121`) expects `nvkm_devinit_disable()` to return a bitmask of disabled engines:
```c
	if (base->post) {
		u64 disable = nvkm_devinit_disable(base);
		if (!(disable & (1ULL << NVKM_ENGINE_DISP))) {
			if (nvkm_rdvgac(device, 0, 0x00) ||
			    nvkm_rdvgac(device, 0, 0x1a)) {
				base->post = false;
			}
		}
	}
```
Because `nvkm_devinit_disable()` always returns `0`, `!(disable & (1ULL << NVKM_ENGINE_DISP))` is always true even after `gm107_devinit_disable()` has just called `nvkm_subdev_disable(device, NVKM_ENGINE_DISP, 0)`.

**Fix direction:** Either check whether `NVKM_ENGINE_DISP` was actually disabled on `device` (e.g., via `nvkm_subdev_disabled()` / `device->disable_mask` after calling `nvkm_devinit_disable(base)`) or have `nvkm_devinit_disable()` return the disabled-engine mask so `gf100_devinit_preinit()` skips the VGA CRTC heuristic on headless GPUs.

### Issue 2 — Unsigned underflow in `gp102_ram_new()`

In `drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgp102.c:12-30`:
```c
	const u32 rsvd_head = ( 256 * 1024); /* vga memory */
	const u32 rsvd_tail = (1024 * 1024); /* vbios etc */
	u64 size = fb->func->vidmem.size(fb);
	...
	return nvkm_mm_init(&(*pram)->vram, NVKM_RAM_MM_NORMAL,
			    rsvd_head >> NVKM_RAM_MM_SHIFT,
			    (size - rsvd_head - rsvd_tail) >> NVKM_RAM_MM_SHIFT,
			    1);
```
The unsigned subtraction wraps when `size < (u64)rsvd_head + rsvd_tail`. At the exact reservation boundary, or with less than one full page left above it, the shifted result is zero. A guard needs to handle both conditions.

**Fix direction:** Validate `size` before calling `nvkm_ram_new_()` (requiring at least one `NVKM_RAM_MM_SHIFT` page after `rsvd_head + rsvd_tail`, and returning `-EINVAL` with a clear `nvkm_error()` message otherwise). A candidate guard compiled cleanly under arm64 Kbuild and passed seven offline boundary unit tests (covering `0`, `960 KiB`, exact reservation boundary, minimum valid page, and `8 GiB`).

---

## Scope Notes

- We have **not** yet run a forced-POST (`nouveau.config=NvForcePost=1`) hardware probe on the P4, so we do not claim whether `gm200_devinit_post()` succeeds in initializing the P4's GDDR5 once `base->post` stays `true`.
- We also cannot prove whether the host reset on the stock probe was caused directly by the `gp102_ram_new()` wrap or by a later uninitialized-VRAM access. Both code defects are independently demonstrable from source and hardware register measurements.
