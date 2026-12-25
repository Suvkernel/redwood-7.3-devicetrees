# redwood devicetrees for Linux 7.3

The devicetrees for the Redmi Note 12 Pro 5G / POCO X5 Pro 5G (`redwood`,
SM7325 "yupik") on Linux 7.3. This repository also tracks the status of the
7.3 port.

- `qcom/yupik.dts` builds the SoC base dtb (`yupik.dtb`).
- `qcom/redwood-overlay.dtso` builds redwood's board overlay (`dtbo.img`).

The `redwood-*.dtsi` files describe the board hardware: audio, camera,
touch, fingerprint, haptics, IR, NFC, Wi-Fi, Bluetooth, IPA, video,
FastRPC, crypto, thermal and the two M20 panel variants (120, 110, 100, 90
and 60 Hz).

The 7.3 kernel uses the same devicetrees as 6.18, unchanged. The dtb in
`vendor_boot` stays as it is, and only `dtbo.img` is rebuilt.

## Repositories

| Repository | Contents |
|---|---|
| [redwood-7.3-kernel](https://github.com/xiaomi-sm7325-devs/redwood-7.3-kernel) | The kernel: ACK `android18-7.3` + `-lts` (7.3.5) with Qualcomm's lahaina/yupik platform |
| [redwood-7.3-modules](https://github.com/xiaomi-sm7325-devs/redwood-7.3-modules) | Vendor and redwood modules, build scripts |
| **redwood-7.3-devicetrees** (this one) | dtb, dtbo and the status below |

## Building

The dtb and dtbo are preprocessed with Clang and compiled with the kernel's
`dtc`, so build the kernel first. The kernel's `build.sh dtbo` step does
all of this. To run it by hand:

```sh
export R=~/r73    # holds redwood-7.3-kernel, out/ and this repository
bash $R/redwood-7.3-modules/bringup/build-dt.sh
python3 mkdtboimg.py create dtbo.img $R/out-dt/redwood-overlay.dtbo
```

The output is `$R/out-dt/yupik.dtb` and `redwood-overlay.dtbo`.
`mkdtboimg.py` is AOSP's, from `system/libufdt/utils/src`.

## Status

Last updated 2026-12-20, on 7.3.5 (build 69) with PixelOS 17.2 QPR2.

### Kernel and core

| Item | State | Notes |
|---|---|---|
| Boot | Works | 281 modules, all load, no deferred probes |
| UFS storage | Works | Fast SMMU allocator fixed for 7.x |
| Rust | Works | ashmem and the Rust Binder |
| Root | Works | KernelSU-Next v3.4.2 built in, SUSFS v2.4.0 |
| Scheduler | Works | WALT disabled: EAS, schedutil, CASS, PELT 16 ms half-life |
| cpuidle | Works | TEO |
| Stability | Partial | Freezes on early builds. A matching CASS crash is fixed in build 55, longer runs pending |
| Deep sleep | Not checked | |
| Vendor driver merge | Partial | 29 core Qualcomm files still carry their 6.18 versions |

### Peripherals

| Item | State | Notes |
|---|---|---|
| Display | Works | M20 panel, 1080x2400, up to 120 Hz |
| GPU | Works | Adreno 642L |
| Touch | Works | Goodix Berlin-D with double tap to wake |
| Modem, mobile data | Works | Both SIMs, 5G |
| Wi-Fi | Works | WCN6750, qcacld-3.0 |
| Speaker | Works | AW88261 on the 4-slot TDM from the ACF profile, with V/I feedback |
| Calls, earpiece, microphones | Works | |
| Headphones | Works | 3.5 mm and USB-C, calls through USB audio offload |
| Camera | Works | All four sensors probe, preview runs |
| Bluetooth | Works | WCN6750, A2DP offload |
| Fingerprint | Works | Goodix, enrolled prints kept |
| Sensors | Works | 50 sensors |
| Charging | Works | |
| Vibration, IR | Works | AW8697, `lirc0` |
| NFC | Off | The IN variant has no NFC controller |

### Android

| Item | State | Notes |
|---|---|---|
| PixelOS 17.2 (QPR2) | Works | NetBpfLoad is given a 7.2 release until the ROM supports 7.3 |

## Fixed on 7.3

| Symptom | Cause | Fix |
|---|---|---|
| Reboot with `boringssl-self-check-failed` | `gki_defconfig` sets `arm64.no32bit_el0` | Removed in `redwood.config` |
| No display or touch | The shared GPIO scan claimed the panel reset line | Scan disabled for redwood |
| Panic in `msm_drm` init | 7.3 requires bridge atomic state | Stock state helpers |
| Oops in `av8l_fast_map_sg` after unlock | `bitmap_find_next_zero_area()` returns `size` when full on 7.x | Bounds checks changed to `>=` |
| No SIM, modem watchdog | The QRTR HELLO moved to `af_qrtr.c` in 7.3 | 7.3 `af_qrtr.c` restored |
| Reboot with `netd1shot-fail` | No netd program variant for 7.3 on QPR2 | 7.2 release reported to NetBpfLoad |
| `su` returns permission denied | arm64 7.3 passes the first syscall argument in `orig_x0` | KernelSU fix from upstream |
| Freeze while pushing RT tasks | CASS dereferenced a NULL `exec_ctx` | Fall back to `sched_ctx` |
| Double tap to wake does nothing | No blank event on screen off: DPMS check read the new CRTC state | Read the old state |
| Speaker crackles as the volume goes up | 7.x aw88261 replaced the profile's TDM slots with I2S defaults, cutting the V/I feedback, and dropped the profile volume | Keep the profile's format and volume |
| Menu was the cpuidle governor | menu outranks teo when both are built | Build TEO only |
| Calls hang on a USB-C headset | The ADSP routes call audio through the USB audio offload service, which was not built | Service built and adapted to 7.3 |
| Oops in the USB audio endpoint after hanging up | The offload path freed the endpoint while the USB HAL still had the PCM open | Leave it to the HAL while it is open |
| No earpiece audio on some calls | The amp start ran before the I2S clock was up and gave up | Start the amps from a worker that retries |
| Deprecated workqueue warning at boot | 7.x deprecates `system_wq` and `system_unbound_wq` | Every built caller moved to the new queues |

## Testing safely

Gatekeeper lives in the TEE, and both slots share it. On an empty /data,
gatekeeperd finds no `/data/misc/gatekeeper/.coldboot` and wipes every
enrolled user once setup completes or a credential is set. The other slot
then rejects the correct PIN. Every test boot with a non-daily /data must
create `.coldboot` or set `ro.gsid.image_running=1`, and must not finish
setup or set a lock.

Earlier notes: [README-6.12.md](README-6.12.md) and [STATUS.md](STATUS.md).

Ported and maintained by Suvojeet Sengupta.
