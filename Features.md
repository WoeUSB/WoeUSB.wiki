This article describes several features that WoeUSB provides.

## Legacy PC Booting Support
(a.k.a. BIOS, MBR, or UEFI CSM booting support)

WoeUSB supports booting the Windows installer from legacy PC firmware a.k.a. BIOS, a GNU GRUB bootloader is installed as the main boot code and is used to chainload the Windows Boot Manager(BOOTMGR).

## UEFI Native Booting Support
WoeUSB supports booting the Windows installer from UEFI, the modern PC firmware natively without the need of the Compatibility Support Module(CSM).  This includes all Windows releases from 7 upwards.

**NOTE:** Only medias with 8 upward Windows BOOTMGR bootloaders are compatible with Secure Boot

## NTFS Filesystem Support
Thanks for the [Rufus](https://rufus.akeo.ie/)'s UEFI:NTFS loader, WoeUSB now supports using NTFS as the storage device's target filesystem and boot from it with Legacy PC/UEFI booting.

**NOTE:** The OFF/DISABLED/UNSUPPORTED state of Secure Boot is **required** if NTFS isn't supported by the UEFI firmware itself.  [Blame Microsoft.](https://github.com/pbatard/uefi-ntfs#limitations)

**NOTE:** Internet access is required, the UEFI:NTFS loader will be downloaded in runtime.

## Customizable Target Filesystem Label
Filesystem Label is customizable upon bootable device creation in `--device` creation mode, remove the need to rename it afterwards.

## Advanced Error Detection
WoeUSB will bail out instantly if any problems are detected, and help user to diagnose the problem.



