# SM8250-AC (OnePlus 9R / lemonades) 5.4 Kernel Port — Scaffold

## Goal
Build a bootable **Linux 5.4** kernel for **SM8250-AC / OnePlus 9R (lemonades, instantnoodle family)** by forward-porting the device-specific SM8250 support from the working 4.19 OnePlus kernel onto an Android 5.4 kernel base.

## What we already have (working)

| Item | Status | Source |
|---|---|---|
| ACK 5.4.302 GKI build | ✅ builds in CI | `android12-5.4` (common kernel) |
| OnePlus 9R 4.19 reference build | ✅ builds in CI | `h0cheung/kernel_oneplus_sm8250` (CAF 4.19) |
| Device kernel config | ✅ extracted | `kernel-config` (from running device, 4.19.325) |

## Why this is hard
SM8250 shipped with **4.19**. A 5.4 port is not a config change — it requires forward-porting:
- Qualcomm MSM/SM8250 (kona) platform support
- Device trees (DTS/DTBO) for OnePlus 9R
- Techpack drivers (audio, camera, display, data, video)
- OnePlus-specific drivers (tri-state key, oplus features, touch, etc.)
- Vendor HAL/kernel ABI expectations (boot image header, modules, DTB/DTBO layout)

## Base choices (pick one)

1. **ACK android12-5.4 + vendor overlay (recommended start)**
   - Start from clean ACK 5.4.
   - Copy/port SM8250 vendor dirs from 4.19 reference.
   - Highest compatibility with GKI userspace expectations, but most porting work.

2. **CAF msm-5.4 for a close SoC + SM8250 backport**
   - Use a CAF 5.4 tree that already has kona/sm8250 support (if available).
   - Less driver porting, but must match device/vendor ABI.

3. **Hybrid (practical)**
   - Use ACK 5.4 as base, cherry-pick CAF 5.4 SM8250 commits where available, then fill gaps from 4.19.

## Components to port (from 4.19 reference)

### Must-have (boot)
- `arch/arm64/boot/dts/vendor/qcom/kona*.dts*` + OnePlus 9R overlays (`*instantnoodle*`, `*lemonades*` if present)
- `arch/arm64/configs/vendor/kona-perf_defconfig` (+ fragments)
- `techpack/` (audio, camera, display, datarmnet, video) — SM8250 depends heavily on these
- `drivers/clk/qcom/`, `drivers/soc/qcom/`, `drivers/gpu/drm/msm/` (kona-specific changes)
- `drivers/pinctrl/qcom/`, `drivers/power/`, `drivers/usb/`, `drivers/input/touchscreen/`
- `drivers/oneplus/` (device features)
- Boot image packaging (DTB/DTBO, cmdline, header version — device uses boot header v2)

### Likely conflicts / manual work
- 4.19→5.4 API changes: `struct timespec`/ktime, VFS, binder, iommu, drm/msm, sched, cgroup, regulator, clk APIs.
- Techpack drivers are written against 4.19 kernel APIs.
- GKI symbol list / ABI (`android/abi_gki_aarch64*`) — may need to disable strict KMI for a device kernel.
- `-mgeneral-regs-only` / FPU usage in vendor drivers (clang vs gcc differences).
- DT binding/header changes.

## Boot image facts (from device)
- Device: OnePlus 9R (lemonades / instantnoodle family), SM8250-AC (kona)
- Current kernel: 4.19.325-cip136 (clang 21 LLD 21)
- Boot slots: `boot_a` / `boot_b`
- Boot header: v2 (dtb in boot image, dtbo separate) — confirm when packaging
- Cmdline includes: `androidboot.hardware=qcom androidboot.console=ttyMSM0 androidboot.memcg=1 ...`

## Suggested execution order

1. **Baseline**: keep 4.19 reference build green (done).
2. **Create port branch/workflow**: build ACK 5.4 but with kona defconfig target (this scaffold).
3. **Copy DTS**: vendor qcom kona + OnePlus overlays into 5.4 tree; adapt Makefiles.
4. **Copy defconfig**: start from device 4.19 `vendor/kona-perf_defconfig`, then `make olddefconfig` against 5.4.
5. **Port techpack**: copy `techpack/` and fix build breaks.
6. **Port platform drivers**: qcom soc/clk/pinctrl/drm/msm deltas needed for kona/OnePlus.
7. **Build iteratively**: fix compile errors until `Image`/`Image.gz-dtb`/dtbo build.
8. **Package boot image**: mkbootimg with device header v2 args + dtb.
9. **Test on device**: fastboot boot (non-destructive) before flashing.

## CI scaffold
- `.github/workflows/build-port-5.4-sm8250.yml` — experimental workflow that:
  - clones ACK 5.4 base
  - clones the 4.19 reference source
  - overlays selected SM8250/device components
  - attempts a build (expected to fail initially; fixes are iterative)

## What needs a human decision / device access
- Exact device codename mapping for 9R (lemonades) DTS selection.
- Whether to target OOS vendor (stock) or LineageOS/AOSP vendor.
- Proprietary vendor module compatibility (WiFi/camera/audio/modem) against 5.4.
- Real device boot testing (I can prepare images, but flashing/boot validation is on-device).

## Status
- [x] ACK 5.4 GKI builds
- [x] 4.19 reference kernel builds
- [ ] Port branch/workflow scaffold
- [ ] DTS overlay compiles
- [ ] Defconfig resolves on 5.4
- [ ] Techpack compiles
- [ ] Full Image boots
