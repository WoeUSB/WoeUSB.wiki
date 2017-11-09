In order for the operation of WoeUSB, several permissions will be assumed(and asked when a much sophisticated privilege mechanism is integrated in the future) to be available.

## Superuser(root) Access(!)
Currently in order to achieve some of the following permissions Superuser(root) access is required.  This requirement may be dropped in the future [when Polkit is integrated](https://github.com/slacka/WoeUSB/issues/53).

## Mounting and Unmounting Filesystems
WoeUSB uses this permission to mount and unmount the source and target filesystems in order to copy files between them

## Wiping Partition Table and/or Filesystem Signatures on a Disk
WoeUSB uses this permission in `--device` creation method to make sure existing signatures won't trigger bug in GNU GRUB bootloader

## Creating New Partition Table on Disk
WoeUSB uses this permission in `--device` to create new partition table(and replace the existing one, if any)

## Creating New Partition on Disk
WoeUSB uses this permission to create target partition and other partitions when needed(i.e. UEFI:NTFS partition for NTFS support)

## Format Existing Partition on Disk
WoeUSB uses this permission in `--device` to initialize a filesystem on target partition.

## Internet Access(!)
WoeUSB uses internet access when --target-filesystem is set to `NTFS` to download Rufus's UEFI:NTFS partition image from its official github repository for NTFS filesystem support.

Currently no data is uploaded to anywhere.

## Writing Partition Image to Partition(dd)
WoeUSB uses this permission to install UEFI:NTFS partition

## File Create/Read/Write access
WoeUSB currently do file access on the following locations:

* files under source filesystem mountpoint(/media/woeusb_source_*)(readonly)
    * For copying source image files to target filesystem
* files under target filesystem mountpoint(/media/woeusb_target_*)(create/write)
    * For copying source image files to target filesystem
    * For installing GRUB bootloader for legacy PC booting support
* files under system temp directory($TMPDIR/WoeUSB.*.tempdir)(create/read/write)
    * For downloading Rufus's UEFI:NTFS partition image

## Disk Raw Write
WoeUSB currently writes to Master Boot Record(MBR) and the post-MBR gap to install GRUB bootloader for legacy PC booting.


