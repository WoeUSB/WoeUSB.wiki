This is the place where questions and answers (if available) are yet included in the officially distributed F.A.Q..  
Feel free to add new questions here.

## WoeUSB Itself
### Why "Woe"?
For anyone that curious about the usage of "Woe", here's the idea from GNU Coding Standard:

> If you do support Windows, please do not abbreviate it as “win”. 
> In hacker terminology, calling something a “win” is a form of praise. 
> You’re free to praise Microsoft Windows on your own if you want, 
> but please don’t do this in GNU packages. Instead of 
> abbreviating “Windows” to “win”, you can write it in full or 
> abbreviate it to “woe” or “w”.

Source: https://www.gnu.org/prep/standards/html_node/System-Portability.html

### Does WoeUSB Compatible with Mac OS?
**No.**  WoeUSB relies on sysfs filesystem and other feature that only provided by the Linux kernel, so as of now it is not compatible with Mac OS.

## Building WoeUSB
### The build failed with `/usr/bin/install: target '<fraction of directory name>/debian/<...>' is not a directory` and `Makefile:<lineno.>: recipe for target 'install-binPROGRAMS' failed`
Currently due to build system's restriction build will likely fail if the **path of the source code contains spaces or single quotes**, Refer issue #84 for more info.

## Creating Bootable Windows Media
### Why does WoeUSB can't find my external usb drive after I use the "eject" button in FileManager etc. to unmount its filesystems?
It probably detaches the entire USB device instead of just unmounting the filesystem, use `umount /dev/sdXN` command(requires root access) or `udisksctl unmount --block-device /dev/sdXN` command in terminal instead.

If you prefer GUI, the "stop" button in GNOME Disks can help.

## Booting from Built USB
### My Windows 7 installation media failed to boot with error regarding to SecureBoot
The EFI bootloader provided by Windows 7 **isn't signed** so it won't be trusted by SecureBoot.  You have to disable SecureBoot to boot this disk

### My USB failed to boot in PC legacy boot mechanism unless the partition's boot flag is set
This is NOT WoeUSB's bug but rather the motherboard firmware's bug, the boot flag is only depended by Microsoft bootloaders but not GNU GRUB that WoeUSB uses, refer [Legacy boot fail when no primary partition is set bootable\[FIRMWARE BUG\] · Issue #97 · slacka/WoeUSB](https://github.com/slacka/WoeUSB/issues/97) for more info.

Please do complain to the motherboard manufacturer about this issue.

## Comparison with Other Counterparts
### Is WoeUSB faster than [Rufus](https://rufus.akeo.ie/)?
Probably not.  Rufus is quite focused on the performance of installation and that WoeUSB isn't quite efficient in the data copying algorithm.

Feel free to send patches to make WoeUSB faster.