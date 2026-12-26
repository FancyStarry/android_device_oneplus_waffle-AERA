# OnePlus Pad Pro (OPD2404 / caihong) AERA device tree

AERA Recovery Project device tree for the OnePlus Pad Pro (OPD2404 / OP5D77L1,
codename `caihong`, Qualcomm SM8650 / Adreno 750). Derived from the OnePlus 12
(`waffle`) AERA tree.

## Hardware notes

- Platform: SM8650 / pineapple, A/B + virtual A/B dynamic partitions, recovery
  partition 0x6400000 (100 MiB), super 15032385536 (dynamic 15028191232).
- Display: dual-DSI CSOT NT36532 3000x2120 DSC video-mode panel (30/48/50/60/90/120/144 Hz).
- Backlight: dual KTZ8866, `/sys/class/backlight/panel0-backlight` (11-bit, max 2047).
- Touch: Novatek NT36532 on SPI (`novatek,nf_nt36532`), modules
  `panel_event_notifier -> oplus_bsp_tp_notify -> oplus_bsp_tp_custom ->
  oplus_bsp_fw_update -> oplus_bsp_tp_common -> oplus_bsp_tp_novatek_common ->
  oplus_bsp_tp_nt36532_noflash`; stylus exposes `touchpanel_pen`.
- Wi-Fi: WCN7850 (`qca_cld3_kiwi_v2`, cnss-kiwi).
- Audio: 6x AW88261 (`oplus_audio_aw882xx`), QTI PAL/AGM.
- Haptics: `qcom-hv-haptics` / `aw8697` (needs verification in recovery).

## Bring-up targets

- Display and touch
- Android 16 FBE decryption
- ADB, MTP, OTG and Fastbootd
- Backup, restore, flashing and format
- Wi-Fi
- Device-matched Adreno 750 graphics acceleration

# Build

### Clone & Sync Source
```
mkdir -p ~/android/AERA_16.0
cd ~/android/AERA_16.0
repo init -u https://github.com/AERA-Recovery/android_manifest -b aera-16.0
repo sync -c -j$(nproc --all)
```
### Clone Device-tree
```
git clone -b caihong https://github.com/FancyStarry/android_device_oneplus_waffle-AERA.git device/oneplus/caihong
```
### BUILD!
```
cd ~/android/AERA_16.0
source build/envsetup.sh
lunch twrp_caihong-bp2a-eng
mka recoveryimage
```
