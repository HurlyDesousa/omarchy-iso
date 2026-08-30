# ASUS Vivobook S15 S5507QA (Snapdragon X Elite)

Notes from a live Omarchy aarch64 install on an ASUS Vivobook S 15
`S5507QA-MA052W` (Snapdragon X Elite X1E-78-100, DTB
`x1e80100-asus-vivobook-s15`). Written so someone with the same laptop can
rebuild it.

Official Omarchy ISOs are **x86_64-only**. This is not omarchy-mac and not
iso.omarchy.org. The install used the unofficial
[birkskyum/omarchy-iso](https://github.com/birkskyum/omarchy-iso)
[PR 129](https://github.com/birkskyum/omarchy-iso/pull/129) artifact
`omarchy-iso-aarch64-5` from [Actions run 33128799299](https://github.com/birkskyum/omarchy-iso/actions/runs/33128799299)
(`aarch64-build.yml` on `integration/encrypted-yoga`). This fork keeps that
workflow and records the Snapdragon workarounds that actually got a disk to
boot.

## What this fork changes in the installer

- `qcom-firmware-extract --install --no-rebuild` is run as **non-fatal** during
  live staging. A wiped or BitLocker Windows partition has no DT blobs, and
  omarchy's `firmware.sh` otherwise aborts the ISO install under `set -e`.
- Target setup already bind-mounts the ISO offline mirror at
  `/var/cache/omarchy/mirror/offline` and `/opt/packages` before
  `omarchy-apply-system`. Keep that bind if you ever have to finish by hand.
- Encrypted installs strip `quiet`/`splash` and add `plymouth.enable=0
  loglevel=7` so the LUKS prompt is not a black OLED panel.
- Chroot finalizers set `OMARCHY_SETUP_CONTEXT=iso-chroot`.

Firmware blobs are **not** in this repo. Fetch them from the official ASUS BSP
with `bin/asus-vivobook-s15-firmware`.

## Disk layout (example from this machine)

- ESP: `nvme0n1p1`
- LUKS2 root: `nvme0n1p2` PARTUUID `1e6cee5f-86c5-4740-8298-fa5ec6a0d8e4`,
  mapper `root`
- Btrfs subvolumes: `@` `/`, `@home`, `@log`, `@pkg`, `@factory`
- Hostname `AsusLaptop`, user `hurly`
- Keyboard: German QWERTZ. Type the LUKS passphrase even if the panel looks
  blank.

Do not copy anyone else's LUKS passphrase or SSH keys.

## Install gotchas

1. **Windows firmware extract.** `omarchy` `firmware.sh` died on missing
   Windows DT blobs after the drive was wiped. Workaround:
   `qcom-firmware-extract --install --no-rebuild || true`
2. **Offline mirror.** `omarchy-apply-system` needs the ISO offline mirror
   bind-mounted at `/var/cache/omarchy/mirror/offline`.
3. **Hand finish on the first box** (the installer on this branch should cover
   it now): `limine-update` UKI `/boot/EFI/Linux/omarchy_linux-aarch64.efi`,
   `omarchy-provision-user --first-install` with
   `OMARCHY_SETUP_CONTEXT=iso-chroot` and `/opt/packages` bind, SDDM
   autologin, factory snapshot.
4. **Black panel on first disk boot.** Missing
   `qcom/x1e80100/ASUSTeK/vivobook-s15/qcdxkmsuc8380.mbn` (`dmesg`: `gpu hw
   init failed: -2`). Temporary fix: copy the Lenovo 21N1 zap shader to that
   path. Replace it with the real ASUS zap from the BSP (below). **Do not**
   copy extra Lenovo DSP firmware onto this board.
5. **LUKS is a blank screen** with `quiet splash`. Strip those, add
   `plymouth.enable=0 loglevel=7` via
   `/etc/limine-entry-tool.d/omarchy-defaults.conf` (this fork writes
   `omarchy-luks-visible.conf`).
6. **No aarch64 Omarchy extras.** `pkgs.omarchy.org` has no aarch64 repo
   (404). `pacman -S grok-bot` fails. Do not `pacman -Sy` expecting Omarchy
   extras.

## Firmware (the useful part)

Official ASUS S5507QA Qualcomm Board Support Package **V1.318.7800.0**,
168.61 MiB, SHA-256
`7D8FA75780FE2A2FD90882AC7C4DCCA21152BA3CD4EB33183BFA6C72F4F20801`.

- Support page: <https://www.asus.com/supportonly/s5507qa/helpdesk_download/>
- Direct (unsigned) URL:
  <https://dlcdnets.asus.com/pub/ASUS/nb/Image/Driver/DriverPackage/43699/SOCPackage_forWebSite_Qualcomm_Z_V1.318.7800.0_43699_1.exe?model=S5507QA>

The `.exe` is a PE with a nested 7z at `.rsrc/ZIP/103` (ARM64 LZMA2). Extract
with `7z`.

On the installed system:

```bash
sudo ./bin/asus-vivobook-s15-firmware
```

Installs into `/usr/lib/firmware/qcom/x1e80100/ASUSTeK/vivobook-s15/`:

| Role | BSP path |
|------|----------|
| ADSP | `Driver/QualcommBSP/Subsystem/qcsubsys_ext_adsp8380_0324_Signed/{qcadsp8380.mbn,adsp_dtbs.elf,adspr.jsn,adsps.jsn,adspua.jsn,battmgr.jsn}` |
| CDSP | `Driver/QualcommBSP/NPU/qcnspmcdm_ext_cdsp8380/{qccdsp8380.mbn,cdsp_dtbs.elf,cdspr.jsn}` |
| GPU / IRIS | `Driver/QualcommBSP/GFX/qcdx8380/{qcdxkmsuc8380.mbn,qcvss8380.mbn}` |

Then `sudo limine-update` (or reboot) so the GPU zap is in the initramfs.

## Hardware status

Works:

- OLED panel (after GPU zap)
- Wi-Fi `ath12k`
- Bluetooth
- Keyboard hid-over-i2c `0B05:4543`
- Touchpad `093A:3016`
- SSH
- LUKS + Btrfs

Firmware should help (not magic by itself):

- Speakers / mics: ADSP never started; also needs kernel `CONFIG_RESET_GPIO`
  and sound DT
- Battery percent: `qcom-battmgr-bat` capacity `EAGAIN` without ADSP +
  `battmgr.jsn`
- IRIS: `qcvss8380.mbn` is in the BSP, but `CONFIG_VIDEO_QCOM_IRIS` is not
  set so decode still will not load

Not a firmware fix:

- Webcam. CAMSS exists but the Vivobook DTS has no camera / CCI / CSIPHY /
  sensor nodes; `OV02C10` / `OV08X40` are not built. Needs kernel + DT,
  deferred on purpose.

## Building the aarch64 ISO

See `.github/workflows/aarch64-build.yml`. On this fork:

```bash
./bin/omarchy-iso-make --arch aarch64
```

Credit: [birkskyum/omarchy-iso#129](https://github.com/birkskyum/omarchy-iso/pull/129).
