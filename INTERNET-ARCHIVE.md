# Internet Archive Submission — Suggested Metadata

Suggested metadata for mirroring this archive on
[archive.org](https://archive.org), to provide long-term redundant
preservation alongside the GitHub repository/release.

## Suggested title

```
Phrozen Make XL — Original Raspberry Pi Controller SD Card Image (Archival Recovery Image)
```

## Suggested description

```
Full bit-for-bit SD card image, boot files, and nanoDLP diagnostics from the
Raspberry Pi controller of an original Kickstarter-era Phrozen Make XL resin
3D printer.

The Phrozen Make XL is a discontinued printer. Its controller ran a
Phrozen-customized build of nanoDLP (build 1829) on Raspbian, driving a RAMPS
motion controller over serial (/dev/ttyS0 @ 115200) and a 2560x1600 LCD
masking display at 75 micron XY resolution.

This archive is preserved so other owners of this hardware can recover or
restore a working controller SD card if their original fails. It is a
preservation/recovery archive, not a commercial product, and does not claim
ownership of Phrozen, nanoDLP, Raspberry Pi OS, or any other third-party
software included in the image. See LICENSE-NOTICE.md in the accompanying
GitHub repository for full licensing detail.

Image verified with SHA-256 at time of capture and again before publication.
Provided as-is, with no warranty.
```

## Suggested subject tags

```
phrozen
phrozen make xl
resin printer
sla printer
dlp printer
3d printing
nanodlp
raspberry pi
raspbian
ramps
sd card image
firmware archive
retrocomputing
preservation
kickstarter
discontinued hardware
```

## Suggested collection / category

- Primary: **Software Library: Vintage Computing** (or **Community
  Software**, depending on current Internet Archive category naming)
- Secondary/alternate: **Computers & Technology** → **Community Software** →
  firmware/appliance images

(Internet Archive's exact collection taxonomy changes over time — pick the
closest available match to "vintage/community software / firmware image" at
upload time.)

## Media type

`software` (disk image / firmware archive)

## Files to upload

- `Phrozen-Make-XL-original.img.gz` — full SD card image
- `Phrozen-Make-XL-original.img.gz.sha256` — checksum for the image
- `Phrozen-Make-XL-boot-files.tar.gz` — boot partition file copy
- `nanodlp.debug.-1993014395.zip` — nanoDLP diagnostic/config bundle
- `SHA256SUMS` — combined checksums for all of the above
- `README.md`, `RESTORE.md`, `MACHINE-DETAILS.md`, `LICENSE-NOTICE.md` —
  documentation (upload as-is or combined into a single PDF/text description)

## Copyright / preservation note

```
This item is an archival preservation copy of firmware and software
originally distributed with a Kickstarter-era Phrozen Make XL 3D printer.
The uploader does not claim copyright over the Raspberry Pi OS (Raspbian),
Linux kernel, Broadcom/Raspberry Pi firmware, nanoDLP, or any other
third-party software contained in this image — all original copyrights and
licenses remain with their respective holders. This item is shared solely
to enable recovery and continued operation of legacy, discontinued hardware
by its existing owners, under Internet Archive's software preservation
mission. If you are a rights holder with concerns about this upload, please
use Internet Archive's standard takedown/contact process.
```
