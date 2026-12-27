# Device compatibility gate

Do not install a kernel merely because it compiled.

Before treating a cloud artifact as installable, compare all of the following:

- `uname -r` on the handheld and the build's `kernel.release`.
- Exact ArkOS/dArkOS image build and downstream patch set.
- Device tree model and the active DTB selected by the bootloader.
- Kernel config and module ABI.
- Required module dependencies and firmware.
- Existing boot partition layout and recovery method.

The user's previously shared `boot.ini` referenced `rk3326-r35s-linux.dtb` and a panel-selection mechanism. That file alone does not establish the running kernel version or complete device configuration.

## Capture on the R36S

If a trusted terminal becomes available, collect:

```sh
uname -a
uname -r
cat /proc/cmdline
cat /proc/device-tree/model 2>/dev/null
zcat /proc/config.gz 2>/dev/null | grep -E 'CONFIG_(MEDIA_SUPPORT|VIDEO_DEV|VIDEO_V4L2|USB_VIDEO_CLASS|MODULES)='
```

Keep the full output with the SD-card image backup.

## Install gate

Installation instructions must only be added after the built release string, module tree, target DTB and downstream source match the user's actual firmware. Test only on a spare SD card with a verified full-card backup.
