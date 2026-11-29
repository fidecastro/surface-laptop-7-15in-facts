# Everyday Hardware Status — Surface Laptop 7 15" (`microsoft,romulus15`)

What works in daily use under Linux, measured on one retail unit (Surface UEFI `175.361.235`, SAM `27.101.139.0`) running Omarchy on its arm64 kernel, `7.3.0` to `7.3.6`, in November 2026. The laptop boots from a Device Tree at EL1; Secure Boot is off.

Rows marked **fixed upstream** were broken on a stock install of 14 November 2026 and work after changes that have since merged into Omarchy's packages; other distributions need the same Device Tree nodes and firmware. Pull request numbers are in `omacom/omarchy` and `omacom/omarchy-pkgs`.

USB4, Thunderbolt docks and external GPUs are covered in [../usb4-pcie/](../usb4-pcie/bringup-findings.md); mainline and Omarchy kernels have no USB4 host support for this laptop, so on them the USB-C ports carry USB 3, DisplayPort alternate mode and Power Delivery only.

---

## 1. Works

| Component | State |
| --- | --- |
| Internal display | 2496×1664 at 120 Hz, backlight control. The kernel logs an unknown-panel warning at each boot; harmless (fix proposed, `omarchy-pkgs#2862`) |
| GPU | Adreno X1-85 on `msm` / freedreno; runs a Wayland compositor |
| Screen and keyboard at the disk-unlock prompt | Fixed upstream (`omarchy#18967`): the early display and Surface Aggregator modules must be in the initramfs |
| Wi-Fi | WCN7850 on `ath12k`: 6 GHz and Wi-Fi 7 rates. The firmware supplies no address to Linux; a stable one has to be set by a package or rule |
| Bluetooth | Works once the controller is given an address the same way |
| Touchscreen | Fixed upstream (`omarchy-pkgs#2827`). HID device `045E:0C6F`, driven by `iptsd`. `PositionSlop = 0.25` stops taps being read as drags (`omarchy-pkgs#2840`) |
| Touchpad | `iptsd`. Scroll, pinch and swipes work; press-to-click, press-and-drag and two-finger press need `iptsd` to read the pad's force-button report `0x96` (fixed upstream, `omarchy-pkgs#2840`; offered to `linux-surface/iptsd#237`) |
| Speakers, internal microphones | Work |
| Headphone jack, headset microphone | Fixed upstream (`omarchy-pkgs#2819`); output follows the plug. Headset microphone gain is a little high |
| External display over USB-C | Both ports, DisplayPort alternate mode, with audio. Tested at 1920×1080, 60 Hz; the laptop powers the monitor |
| USB-C charging | Both ports, 44 to 47 W with Power Delivery |
| Surface Connect charging | Works |
| Charge limit | Settable without root through UPower (stop at 80%, resume at 75%); charging stopped at exactly 80% |
| Keyboard, function keys, keyboard backlight | Work |
| NVMe, CPU frequency scaling, thermal sensors, lid switch, ADSP and CDSP | Work |
| microSD reader | Realtek RTS5261 on `rtsx_pci`. A 32 GB card ran at UHS-I SDR104: 14.7 MB/s written, 76.5 MB/s read back intact |
| USB | USB 2.0 storage on both USB-C ports and the USB-A port; a 5 Gb/s device on one USB-C port. A fast drive on every port was not tested |
| Hardware video decode | Fixed upstream (`omarchy-pkgs#2827`, firmware in `#2821`). H.264, HEVC and VP9 at 1080p through `v4l2m2m` in ffmpeg and mpv, frames identical to software decode |
| Hardware video encode | H.264 and HEVC at 1080p30 through ffmpeg (42 dB PSNR at 6 Mb/s) |
| Power profiles | Power saver, balanced and performance take effect. Idle draw about 5.3 W with the screen on, about 2 W with it off |

---

## 2. Works with a caveat

| Component | What to know |
| --- | --- |
| Sleep | Deep sleep works and drew **0.347 W over 9.1 h**. On a stock install the laptop wakes by itself about 35 s after suspending: the lid-switch line and the USB wake lines fire. It stays asleep with a udev rule that disables wake on the lid switch and the three USB controllers. With a USB-C monitor attached it still woke within 10 to 20 s. Reported as `omarchy#18970` |
| Waking | Only the power button wakes it. Keyboard, touchpad and opening the lid do not |
| Front camera | OV02C10 through libcamera and PipeWire; works in a browser; the indicator light works. Two defects: it runs at **18.78 fps** where 30 is intended, because the sensor's reference clock is 12 MHz and the Device Tree says 19.2 MHz (30.22 fps with the fix, `omarchy-pkgs#2874`); and the picture is dark and nearly colourless indoors, because libcamera has no tuning file or sensor helper for this sensor |
| Heat and the fan | Under full CPU load the cores reach 96 °C within seconds and are throttled to about half speed. The Surface controller starts the fan from a board sensor that lags the chip by 40 to 60 s. Setting a fan floor from the chip's own sensors started the fan within 6 s and gave about 10% more work over a 60 s load. A kernel change to expose the fan minimum is proposed (`omarchy-pkgs#2980`) |
| CPU boost | The firmware grants the 4012.8 MHz step on cores 4 to 11 (+17% on one thread). It is off by default, and with it on the `schedutil` governor never requests it; only `performance` does. Geekbench 6.7.1, three runs each: 2518 single / 14052 multi as shipped; 2839 / 14291 with boost and `performance` |
| Clock | The clock can be hours wrong at boot until NTP corrects it: the firmware keeps time in the Surface Aggregator (SAM) and rewrites the PMIC clock's offset each boot. Proposed fix: use SAM's clock as the RTC (`omarchy-pkgs#2847`) |
| Battery reporting | Capacity figures are correct (63.83 Wh design). The kernel's battery device shows a placeholder identity and 0 cycles; the real values are available from the Surface controller |
| Hardware video in Chromium | Software by default. Hardware decode worked with a VA-API driver for the Iris decoder and a patched decoder module (proposed, `omarchy-pkgs#2950`, `#2951`) |

---

## 3. Does not work, or not usable

| Component | State |
| --- | --- |
| IR camera, face unlock | The sensor and infrared emitter worked in a local trial with a driver that limits the emitter's on-time (`omarchy-pkgs#2874`). No face-unlock software was set up |
| NPU | Not usable: the kernel side is present (CDSP running, FastRPC nodes), there are no userspace or DSP-side libraries |
| TPM | Absent under Linux |
| KVM | Unavailable: Linux runs at EL1 (see [../firmware/el2-tradeoffs.md](../firmware/el2-tradeoffs.md)) |
| Hibernation | Not set up or tested |

---

## 4. Not tested

AV1 hardware decode; the camera in daylight; a pen (Microsoft lists none for this model); a fast USB 3 drive on each port.
