# Ubuntu Touch for Google Pixel 3 (blueline): image downloads

Pre-built, unofficial Ubuntu Touch `24.04-2.x` (Halium 12) images for the Pixel 3.
Download them from this repository's Releases page.

Source code, feature status and install instructions:
<https://gitlab.com/Ayirus/google-blueline>

The kernel is built from
[LineageOS/android_kernel_google_msm-4.9](https://github.com/LineageOS/android_kernel_google_msm-4.9)
at `b4678afcb`, plus the patches in `patches/kernel` of the source repository.

## Credits

- [juthinikhil](https://github.com/juthinikhil/Ubuntu_touch_Port): original blueline Halium 12 port this is based on
- Alfred Neumayer (UBports): AppArmor 4.10 backport, from the Pixel 3a kernel
- UBports Pixel 3a (sargo) port: dynamic-partition ramdisk helper and vendor init overrides
- LineageOS: msm-4.9 kernel base
