Linux 7.3.8 for the Xiaomi Pad 5 (nabu)
=======================================

Mainline Linux for the Xiaomi Pad 5 (codename nabu, Snapdragon 860 / SM8150). It runs the tablet on
**VibeOS** (Debian unstable with Mobian's repository) with GNOME and GDM, next to LineageOS.

The tree is [Kumar-Jy's nabu kernel](https://github.com/Kumar-Jy/linux), branch `nabu/7.3.y`, at their
release v7.3.6-0 (commit `97375316e260`), imported as one snapshot commit of their tree (their full history
is in their repository), plus the VibeOS commits listed below. All of the Xiaomi Pad 5 support in this
tree is Kumar-Jy's work, built on the SM8150 work of [sm8150-mainline](https://github.com/sm8150-mainline/linux),
postmarketOS and mainline Linux.

Branches
========

* `main`, this one: Linux 7.3.6, kernel release `7.3.6-nabu`. The kernel of VibeOS 0.1.5. A tablet installed
  then keeps it through package updates: no package rewrites `boot_b`.
* `nabu-7.3.8`: Linux 7.3.8, kernel release `7.3.8-nabu`, on Kumar-Jy's `nabu/7.3.y` of 2026-12-07. The
  kernel of VibeOS 0.1.8's image for the Xiaomi Pad 5. It has its own README.md.

Releases
========

The kernel each VibeOS release ships for the Xiaomi Pad 5 is tagged here:

- `vibeos-0.1.5` (on `main`): VibeOS 0.1.5. The kernel, modules and boot image of this tree at that point,
  and its `qcom-camss` module with the two camss fixes the tag carries.
- `vibeos-0.1.8` (on `nabu-7.3.8`): VibeOS 0.1.8's image for the Xiaomi Pad 5, with Linux 7.3.8.

What works
==========

Checked on a Xiaomi Pad 5 (Wi-Fi model) running VibeOS with this kernel, November 2026; the brightness, the
compass and Bluetooth pairing in December 2026:

| Part | State |
| --- | --- |
| Display | 1600x2560 at 120 Hz over dual DSI; rotation from the accelerometer; brightness (KTZ8866 backlight) |
| Touchscreen | NT36523, ready from the initramfs (see the known issues) |
| GPU | Adreno 640 with Mesa: OpenGL (Freedreno) and Vulkan (Turnip); GNOME Shell runs on it |
| Wi-Fi | WCN3998 (`ath10k_snoc`), 2.4 and 5 GHz |
| Bluetooth | the WCN3998's Bluetooth: powers up with its firmware, scans and pairs (a headset is paired); audio not checked yet |
| Speakers | the four CS35L41 amps (VibeOS adds a speaker protection filter in PipeWire) |
| Microphones | through the WCD9340 codec on SLIMbus, every capture (see the revert below) |
| Cameras | OV13B10 rear and OV8856 front, through camss and libcamera (software ISP): photos and 1080p video; colours not tuned yet |
| Video | Iris hardware decode of H.264 |
| Sensors | accelerometer, ambient light sensor and magnetometer (the compass points right) through the SLPI's sensor core (hexagonrpcd and libssc in userspace) |
| Battery | charge level and rate |
| USB | device mode (gadget network) |

Known issues
============

* **No hardware video encoding.** Iris's encoder resets the tablet, so VibeOS records video with a software
  encoder.
* **HEVC and VP9 play in software.** Iris's HEVC decoding crashes its firmware, so only H.264 is decoded in
  hardware.
* **Cameras: no tuning yet.** libcamera has no sensor helpers or tuning files for the OV13B10 and OV8856,
  so its software ISP runs uncalibrated: the colours are off.
* **Touch can stay dead after a boot** until the screen goes off and on once (2 of 4 boots in November): the
  touch firmware download fails when the probe runs before the panel's first power-on. Fixed on `nabu-7.3.8`.
* **Charging is slow, about 8 W.** USB PD charging runs at 9 V through the PM8150B alone: the 33 W charge
  pump (LN8000, `charger@51` in the device tree) does not answer (its driver finds no LN8000 at 0x51), so
  there is no fast charging.

Not done
========

* **Sleep: the screen goes off, the tablet does not suspend.** The power key turns the screen off and on.
  System suspend is off: VibeOS sets `AllowSuspend=no` for the Xiaomi Pad 5, so with the screen off the
  tablet stays awake.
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

On top of Kumar-Jy's v7.3.6-0:

* **`arch/arm64/configs/vibeos-nabu.config`**, a fragment merged over `nabu_defconfig`. It names the
  kernel `7.3.6-nabu`, drops DWARF, turns off platforms that cannot be a Xiaomi Pad 5, builds in the GENI
  SPI bus (the touch controller sits on it, and touch must not wait for the root filesystem), and adds the
  options every VibeOS device kernel carries (zram, erofs, uinput, YAMA, lockup detectors, USB HID, Wi-Fi,
  Bluetooth, serial and touch peripherals).
* **Revert "ASoC: codecs: wcd934x: stop capture port before tearing down SLIM channel"** (c5834329a6cb).
  With it, only the first capture after the codec probes carried audio: every later stream read one frozen
  sample per channel, and the codec reported "underflow error on TX port 5" as it started. Writing 0 to the
  TX port's config at stop, before the channel is torn down, leaves the port dead for the next stream. With
  the revert, back-to-back captures all carry audio.
* **camss: every VFE line's pads are set up before its video nodes are registered.**
  `msm_vfe_register_entities()` registered line 0's video node before lines 1 to 3 had their media pads,
  and udev's `v4l_id` opens a node as soon as it appears. `video_open()` then reached `camss_find_sensor()`
  for every line of the VFE and dereferenced the pads of a line not set up yet. That NULL pointer oops left
  the VFE's power lock held, so every later open of a video node hung. Now all 16 video nodes open and
  return.
* **camss: `camss_find_sensor()` returns no sensor for an entity without pads**, as a guard.
* **"media: qcom: camss: Power pipeline only when streaming"** (upstream 164202f68203, in Linux since
  v6.17), applied again: the import of the nabu camss had undone it. With the pipeline powered from
  `open()`, PipeWire's libcamera monitor, which keeps a video node open, held VFE0 powered at its highest
  clock from early boot, and CSID and VFE resets then timed out. Now a node held open costs nothing,
  and the pipeline powers up for streaming only.
* **camss: a CSID that fails to power on puts its VFE back.** `csid_set_power()` took the parent VFE first
  but returned on its error paths without putting it, so each failed CSID power-on left the VFE powered
  for good. The error paths now unwind in order and put the VFE last.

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

The kernel release is `7.3.6-nabu`. Pass `LOCALVERSION=` to every make, or it gains a `+`.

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
