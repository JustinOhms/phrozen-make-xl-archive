# Phrozen Make XL — Archival Recovery Image

This repository preserves the original Raspberry Pi controller SD card image
from a **Kickstarter-era Phrozen Make XL** resin 3D printer, along with its
boot files and nanoDLP diagnostics. It is published so other owners of this
now-discontinued machine can recover, restore, or clone a working controller
card if theirs fails.

The disk image is a full, bit-for-bit `dd` copy of the original SD card and
was verified with SHA-256 immediately after imaging.

## What this is

- A **preservation archive**, not an actively maintained product or a
  commercial offering.
- Intended for owners of the original **Phrozen Make XL** printer whose
  Raspberry Pi controller SD card has failed, been lost, or corrupted, and
  who need to restore a working image to keep their (now-legacy) printer
  operating.
- The Phrozen Make XL and its stock controller software are long
  discontinued; this archive exists because no other public backup was
  available.

## Hardware and software details

| Item | Value |
|---|---|
| Printer | Phrozen Make XL |
| Controller SBC | Raspberry Pi (BCM2709, Pi 2 Model B class) |
| OS | Raspbian GNU/Linux 8 (Jessie), kernel 4.1.18-v7+ |
| Print server software | Phrozen-customized nanoDLP, build 1829 |
| Motion controller | RAMPS (Marlin-derived G-code over serial) |
| Serial device | `/dev/ttyS0` |
| Serial speed | 115200 baud |
| LCD / projector resolution | 2560 × 1600 |
| XY resolution | 75 µm |
| Configuration era | Mostly 2017–2018 |
| Full raw SD card size | 15,811,477,504 bytes |
| Compressed image size | ≈ 444 MB (gzip) |

See [MACHINE-DETAILS.md](MACHINE-DETAILS.md) for the recovered `machine.json`
settings and other configuration specifics pulled from the nanoDLP debug
bundle.

## Archive contents

- **`Phrozen-Make-XL-original.img.gz`**
  Full bit-for-bit SD card image (gzip-compressed), created with `dd` from
  the original controller card.

- **`Phrozen-Make-XL-original.img.gz.sha256`**
  SHA-256 checksum for the compressed image.

- **`Phrozen-Make-XL-boot-files.tar.gz`**
  A tarball of `boot-files/`, a plain-file copy of the FAT boot partition
  (device tree blobs, `config.txt`, `cmdline.txt`, bootloader binaries,
  network templates, etc.) for reference or partial repair without needing
  to mount the full image.

- **`nanodlp.debug.-1993014395.zip`**
  nanoDLP's own diagnostic export: `machine.json`, print profiles, logs,
  kernel/CPU info, and service configuration, captured from the running
  machine.

- **`SHA256SUMS`**
  Combined checksums for all distributable files in this archive.

- **`RESTORE.md`** — step-by-step restore instructions.
- **`MACHINE-DETAILS.md`** — recovered machine/profile configuration.
- **`LICENSE-NOTICE.md`** — licensing and copyright notes for this archive.
- **`INTERNET-ARCHIVE.md`** — suggested metadata for an Internet Archive
  mirror of this material.

## Verifying the checksum

```sh
shasum -a 256 -c Phrozen-Make-XL-original.img.gz.sha256
```

or, using the combined file:

```sh
shasum -a 256 -c SHA256SUMS
```

(On Linux, `sha256sum -c` is equivalent.)

## Restoring the image

Full step-by-step instructions, including how to safely identify and unmount
the target SD card on both macOS and Linux, are in
**[RESTORE.md](RESTORE.md)**. A quick summary:

```sh
# Decompress without deleting the .gz
gunzip -k Phrozen-Make-XL-original.img.gz

# Write to the SD card (macOS example — confirm your disk identifier first!)
sudo dd if=Phrozen-Make-XL-original.img of=/dev/rdiskN bs=4m status=progress
```

> [!WARNING]
> **`dd` overwrites the entire destination disk with no confirmation prompt
> and no undo.** Writing to the wrong device node will silently destroy data
> on that disk. Always double- and triple-check the target device identifier
> before running any `dd` restore command. See RESTORE.md for the exact
> disk-identification steps.

The destination SD card **must be at least as large as the original card**
(15,811,477,504 bytes / ~14.7 GiB raw). A smaller card cannot hold the
restored image; a larger card will work but the extra space will be unused
unless the filesystem is later expanded (e.g. with `raspi-config` or
`resize2fs`).

## Ownership and licensing

This archive is shared strictly for **preservation and hardware recovery**
of discontinued hardware. The author of this repository:

- Does **not** claim ownership of Phrozen, nanoDLP, Raspberry Pi OS
  (Raspbian), or any other third-party firmware, kernel, or software
  contained in the disk image or boot files.
- Is only distributing this material because no official backup or recovery
  channel remains available for this discontinued product.

See [LICENSE-NOTICE.md](LICENSE-NOTICE.md) for full details on what is and
isn't covered by this repository's own license.

## No warranty

This archive is provided **"as is," with no warranty of any kind**, express
or implied, including but not limited to fitness for a particular purpose or
non-infringement. Restoring firmware/OS images to physical hardware carries
inherent risk (including permanent data loss on the destination device). Use
entirely at your own risk.
