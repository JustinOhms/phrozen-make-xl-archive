# Restore Instructions

These are the exact commands to verify, decompress, and restore the
`Phrozen-Make-XL-original.img.gz` archive onto a new SD card.

> [!WARNING]
> `dd` overwrites the **entire destination disk**, with no confirmation
> prompt and no undo. If you target the wrong device, you can silently
> destroy data on your Mac/PC's internal disk or any other attached drive.
> Read every step below and confirm the device identifier carefully before
> running any `dd` command.

> [!NOTE]
> The destination SD card must be **at least 15,811,477,504 bytes**
> (the original card's raw size, ~14.7 GiB) or larger. A smaller card cannot
> hold the restored image.

## 1. Verify the SHA-256 checksum

Do this before decompressing, to confirm the download/copy is intact.

```sh
cd /path/to/Phrozen-Make-XL-original.img.gz   # directory containing the file
shasum -a 256 -c Phrozen-Make-XL-original.img.gz.sha256
```

Linux equivalent:

```sh
sha256sum -c Phrozen-Make-XL-original.img.gz.sha256
```

Expected output: `Phrozen-Make-XL-original.img.gz: OK`

## 2. Decompress the image (without deleting the .gz)

The `-k` (keep) flag preserves the original `.gz` file:

```sh
gunzip -k Phrozen-Make-XL-original.img.gz
```

This produces `Phrozen-Make-XL-original.img` (~15.8 GB) alongside the
untouched `.gz` file.

## 3. Identify the correct disk

### macOS

Insert the SD card, then list all disks:

```sh
diskutil list
```

Look for a disk whose **size roughly matches ~14.7 GB (15.8 GB)** and whose
description matches a USB/SD reader (e.g. `/dev/disk4`), for example:

```
/dev/disk4 (external, physical):
   #:                       TYPE NAME                    SIZE       IDENTIFIER
   0:     FDisk_partition_scheme                        *15.8 GB    disk4
   1:             Windows_FAT_32 boot                    268.4 MB   disk4s1
   2:                      Linux                         15.5 GB    disk4s2
```

Confirm further with:

```sh
diskutil info /dev/disk4
```

Check the `Device / Media Name` and `Total Size` fields match the SD card
reader, not an internal drive. **Do not proceed until you are certain of the
disk number.**

### Linux

Insert the SD card, then list block devices:

```sh
lsblk -o NAME,SIZE,TYPE,MODEL,MOUNTPOINT
```

or:

```sh
sudo fdisk -l
```

Identify the device (e.g. `/dev/sdb` or `/dev/mmcblk0`) by its size
(~14.7 GB / 15.8 GB) and the fact that it shows the boot/root partitions.
**Do not proceed until you are certain of the device name.**

## 4. Unmount the disk

### macOS

Unmount all partitions on the disk (replace `diskN` with your actual disk
number from step 3 — use the *whole-disk* identifier, not a partition
like `disk4s1`):

```sh
diskutil unmountDisk /dev/diskN
```

### Linux

Unmount any auto-mounted partitions (replace `sdX` accordingly):

```sh
sudo umount /dev/sdX*
```

## 5. Restore the image with dd

### macOS

Use the **raw** disk device (`/dev/rdiskN`, with the `r` prefix) for
significantly faster writes than the buffered `/dev/diskN` device:

```sh
sudo dd if=Phrozen-Make-XL-original.img of=/dev/rdiskN bs=4m status=progress
```

### Linux

```sh
sudo dd if=Phrozen-Make-XL-original.img of=/dev/sdX bs=4M status=progress conv=fsync
```

This will take some time (image is ~15.8 GB) — do not interrupt it.

## 6. Sync and eject

### macOS

```sh
sync
diskutil eject /dev/diskN
```

### Linux

```sh
sync
sudo eject /dev/sdX
```

The SD card is now a bit-for-bit restore of the original Phrozen Make XL
controller card and can be inserted into the printer's Raspberry Pi.

## Optional: reclaim free space after restore

If your new SD card is larger than the original, the Linux (root) partition
will still be sized to the original ~15.5 GB. To use the extra space, boot
the Pi once and run `sudo raspi-config` → *Advanced Options* → *Expand
Filesystem*, or resize manually with `parted`/`resize2fs` from another Linux
machine.
