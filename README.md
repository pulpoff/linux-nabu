Linux 7.3.8 for the Xiaomi Pad 5 (nabu)
=======================================

Mainline Linux for the Xiaomi Pad 5 (codename nabu, Snapdragon 860 / SM8150). It runs the tablet on
**VibeOS** (Debian unstable with Mobian's repository) with GNOME and GDM, next to LineageOS.

The tree is [Kumar-Jy's nabu kernel](https://github.com/Kumar-Jy/linux), branch `nabu/7.3.y`, as of
2026-12-07 (commit `edf367b3e9fe`, Linux 7.3.8), imported as one snapshot commit of their tree (their full
history is in their repository), plus the VibeOS commits listed below. All of the Xiaomi Pad 5 support in this
tree is Kumar-Jy's work, built on the SM8150 work of [sm8150-mainline](https://github.com/sm8150-mainline/linux),
postmarketOS and mainline Linux.

Branches
========

* `nabu-7.3.8`, this one: Linux 7.3.8, kernel release `7.3.8-nabu`. The kernel of VibeOS 0.1.8's image for
  the Xiaomi Pad 5.
* `main`: Linux 7.3.6, kernel release `7.3.6-nabu`, on Kumar-Jy's v7.3.6-0. The kernel of VibeOS 0.1.5. A
  tablet installed then keeps it through package updates: no package rewrites `boot_b`.

Releases
========

The kernel each VibeOS release ships for the Xiaomi Pad 5 is tagged here:

- `vibeos-0.1.5` (on `main`): VibeOS 0.1.5. The kernel, modules and boot image of that tree at that point,
  and its `qcom-camss` module with the two camss fixes the tag carries.
- `vibeos-0.1.8` (on `nabu-7.3.8`): VibeOS 0.1.8's image for the Xiaomi Pad 5. The kernel, modules and boot
  image of this branch at that point.

What works
==========

Checked on a Xiaomi Pad 5 (Wi-Fi model) running VibeOS. The last column says when: with this branch's
kernel (7.3.8) in December 2026, by the tablet's owner in December 2026, or with Linux 7.3.6 in November
2026 and not again since.

| Part | State | Checked |
| --- | --- | --- |
| Display | 1600x2560 at 120 Hz over dual DSI; rotation from the accelerometer | 7.3.8 (120 Hz), 7.3.6 (rotation) |
| Brightness | the KTZ8866 backlight follows the brightness setting | owner, December 2026 |
| Touchscreen | NT36523: up at the first unblank also when the probe could not load its firmware, and back after every screen-off | 7.3.8 |
| GPU | Adreno 640 with Mesa: OpenGL (Freedreno) and Vulkan (Turnip); GNOME Shell and the video player run on it | 7.3.8 |
| Wi-Fi | WCN3998 (`ath10k_snoc`), 2.4 and 5 GHz | 7.3.8 (5 GHz), 7.3.6 (2.4 GHz) |
| Bluetooth | the WCN3998's Bluetooth: powers up with its firmware, scans and pairs (a headset is paired); audio not checked yet | 7.3.8 (powered up), December 2026 (paired) |
| Speakers | the four CS35L41 amps (VibeOS adds a speaker protection filter in PipeWire) | 7.3.6 |
| Microphones | through the WCD9340 codec on SLIMbus, every capture | 7.3.6 |
| Cameras | OV13B10 rear and OV8856 front, through camss and libcamera (software ISP): photos and 1080p video; colours not tuned yet | 7.3.6; with 7.3.8 both sensors are found |
| Video | Iris hardware decode of H.264, also after the screen went off and on | 7.3.8 |
| Sensors | accelerometer, ambient light sensor and magnetometer through the SLPI's sensor core (hexagonrpcd and libssc in userspace); the compass points right | owner, December 2026 (compass); 7.3.8 (all three present) |
| Battery | charge level and rate; charging over USB | 7.3.8 |
| USB | device mode (gadget network) | 7.3.8 |

Known issues
============

* **No hardware video encoding.** Iris's encoder resets the tablet, so VibeOS records video with a software
  encoder.
* **HEVC and VP9 play in software.** Iris's HEVC decoding crashes its firmware, so only H.264 is decoded in
  hardware.
* **Cameras: no tuning yet.** libcamera has no sensor helpers or tuning files for the OV13B10 and OV8856,
  so its software ISP runs uncalibrated: the colours are off.
* **Charging is slow, about 8 W.** USB PD charging runs at 9 V through the PM8150B alone: the 33 W charge
  pump (LN8000, `charger@51` in the device tree) does not answer (its driver finds no LN8000 at 0x51), so
  there is no fast charging.

Not done
========

* **Sleep: the screen goes off, the tablet does not suspend.** The power key turns the screen off and on, and
  touch, the display and video come back (checked with 7.3.8). System suspend is off: VibeOS sets
  `AllowSuspend=no` for the Xiaomi Pad 5, so with the screen off the tablet stays awake.
  Two manual s2idle tests with Linux 7.3.8 (December 2026) suspended and woke, one by the power key and one
  on a timer, with the display, touch, Wi-Fi, Bluetooth and audio back. What keeps suspend off:
  - The SLPI (the sensor DSP) crashes at every resume and is restarted. iio-sensor-proxy loses the
    accelerometer then, so rotation stops until iio-sensor-proxy is restarted.
  - The power key press that wakes the tablet is also taken as a screen-off press, so the screen goes dark
    again about 4 s later.
  - The ADSP's glink interrupt fires about 200 times a second, also while suspended, so the SoC reaches no
    deep sleep state (the aosd, cxsd and ddr counts in qcom_stats stay at 0).

  The battery drain with the screen off, and waking by the cover or the charger, are not checked yet.
* Not checked: the pen (none at hand), typing on the keyboard cover (it is detected), USB host mode, the
  headset jack, USB-C headphones, audio over Bluetooth.
* No vibration motor driver.

Changes for VibeOS
==================

On top of Kumar-Jy's `nabu/7.3.y` of 2026-12-07. The camss fixes and the WCD934x capture revert that `main`
carries as VibeOS commits are in Kumar-Jy's tree now, so they are part of the base here.

* **`arch/arm64/configs/vibeos-nabu.config`**, a fragment merged over `nabu_defconfig`. It names the
  kernel `7.3.8-nabu`, drops DWARF, turns off platforms that cannot be a Xiaomi Pad 5, builds in the GENI
  SPI bus (the touch controller sits on it, and touch must not wait for the root filesystem), adds the
  options every VibeOS device kernel carries (zram, erofs, uinput, YAMA, lockup detectors, USB HID, Wi-Fi,
  Bluetooth, serial and touch peripherals), and turns on utilization clamping (`UCLAMP_TASK`,
  `UCLAMP_TASK_GROUP`), so mutter can keep GNOME Shell's main thread on a big core while it animates.
* **NT36523: the firmware is downloaded at the first unblank when probe could not.** The touch controller
  is part of the panel's driver IC, and its firmware only loads while the panel is powered. A probe that
  runs before the panel's first power-on reads 0xFF on every SPI transfer and the download fails; touch
  then stayed dead until the screen went off and on (2 of 4 boots). Now a failed download is retried at
  the next unblank.
* **NT36523: 10 reset-state reads on resume, not 50.** After a panel power-off the IC does not answer
  until its firmware is back, so the 50 reads, 10 ms apart, only delayed touch by about 0.5 s.
* **WCD934x: the MBHC's MCLK holds are counted.** The MBHC core sends more micbias disables than enables,
  and each extra one disabled the external clock below zero (`ln_bb_clk2 already disabled`, a WARNING at
  every headset plug or removal).
* **SLIMbus NGD: no QMI wait when the controller is up already.** The second of two queued "up" works
  waited 10 seconds for a QMI completion already taken (`QMI wait timeout after 10s` at every boot).
* Fixes from Linux 7.4-rc, cherry-picked with their authors: "ASoC: codecs: wcd934x: keep MCLK enabled so
  init writes reach the codec" (34430741db6b), "drm/msm/a6xx: Fix GMU shutdown idle check" (575c09d24b6b),
  "wifi: ath10k: fix status of bundled mgmt tx completions" (51222df62c7a) and "Bluetooth: hci_qca: Don't
  use the serdev port after a failed reopen" (45e28b01e4d0).

Build
=====

With Debian's cross compiler (`gcc-aarch64-linux-gnu`):

```
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- nabu_defconfig
scripts/kconfig/merge_config.sh -m -O out out/.config arch/arm64/configs/vibeos-nabu.config
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LOCALVERSION= Image.gz modules dtbs
make O=out ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LOCALVERSION= INSTALL_MOD_PATH=<dir> INSTALL_MOD_STRIP=1 modules_install
```

The kernel release is `7.3.8-nabu`. Pass `LOCALVERSION=` to every make, or it gains a `+`.

Booting it
==========

The tablet's unlocked bootloader starts an Android boot image, header version 0, page size 4096, with
`Image.gz` followed by `qcom/sm8150-xiaomi-nabu.dtb` as the kernel:

```
cat out/arch/arm64/boot/Image.gz out/arch/arm64/boot/dts/qcom/sm8150-xiaomi-nabu.dtb > Image.gz-dtb
mkbootimg --header_version 0 --pagesize 4096 --base 0x0 --kernel_offset 0x8000 --ramdisk_offset 0x1000000 \
	--second_offset 0xf00000 --tags_offset 0x100 --kernel Image.gz-dtb --ramdisk initramfs.cpio.gz \
	--cmdline "..." -o boot.img
```

The touch module (`nt36523_ts`) and its firmware belong in the initramfs.

VibeOS on the tablet
====================

The Xiaomi Pad 5 has A/B slots. VibeOS uses slot b and leaves slot a to LineageOS:

* VibeOS's boot image goes into `boot_b`, and its root filesystem into a partition of its own, `linux`,
  carved out of `userdata`. Slot a's partitions are never written.
* `fastboot set_active b` starts VibeOS, `fastboot set_active a` goes back to LineageOS. Fastboot: with the
  tablet off, hold Volume Down and press Power.
* A slot the bootloader has not seen marked good falls back to the other slot once its retries run out.

Firmware
========

None is in this tree. The tablet needs its vendor firmware: ADSP, CDSP, SLPI, the modem DSP (it runs the
Wi-Fi firmware), Iris, the GPU's zap shader and Bluetooth.

Credits
=======

* **Kumar-Jy**: the Xiaomi Pad 5 kernel this tree is, and the nabu packages
  ([Kumar-Jy/nabu-pkgs](https://github.com/Kumar-Jy/nabu-pkgs)).
* **sm8150-mainline** ([sm8150-mainline/linux](https://github.com/sm8150-mainline/linux)): mainline Linux
  for Snapdragon 855/860 devices.
* **postmarketOS**: the nabu port and its boot image layout.
