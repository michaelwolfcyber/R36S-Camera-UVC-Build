# R36S Camera UVC Build

Cloud-build scaffolding for the [R36S-Camera](https://github.com/therooftopprinz/R36S-Camera) project.

> **Safety status:** This repository builds and inspects artifacts only. It does not flash an SD card or replace a device kernel. Do not install a kernel produced here until the exact handheld firmware/kernel compatibility and module ABI have been verified.

## Why this exists

The upstream camera project captures USB UVC devices through V4L2. Its documentation explains that stock dArkOS/ArkOS-family kernels may lack the UVC/V4L2 stack and provides a configuration fragment and build notes.

The upstream kernel guide targets a 4.4.189 BSP family using `clone_defconfig` from `lcdyk0517/arkos.bsp.4.4`, branch `rg351`. That is a build target described by upstream documentation, **not proof that it matches every R36S image**.

## Cloud build

1. Open **Actions** in this repository.
2. Select **R36S UVC — inspect and build**.
3. Choose **Run workflow**.
4. Leave the default ref and options unchanged for the first run.
5. Download the workflow artifact only after the run completes.

The initial workflow checks out upstream sources, records source revisions, and runs a conservative source/configuration inspection. It does not publish or install a replacement kernel.

## Required device information before an installable kernel can be produced

The current boot.ini snapshot alone does not identify the running kernel release, full ArkOS image revision, kernel config, module ABI, or all device-specific downstream patches. Before enabling a flashable artifact, capture from the handheld:

```sh
uname -a
uname -r
cat /proc/cmdline
cat /proc/device-tree/model 2>/dev/null
zcat /proc/config.gz 2>/dev/null | grep -E 'CONFIG_(MEDIA_SUPPORT|VIDEO_DEV|VIDEO_V4L2|USB_VIDEO_CLASS|MODULES)='
```

Also retain a full backup of the working microSD card. Test on a spare card.

## Upstream project

- Camera app: https://github.com/therooftopprinz/R36S-Camera
- Kernel notes: https://github.com/therooftopprinz/R36S-Camera/tree/main/kernel

## Important

A kernel Image and its modules must be built from the same source/configuration and match the device's running kernel release and expected ABI. A mismatch can leave the handheld unbootable. This repository intentionally does not automate copying files to the SD card.
