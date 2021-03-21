This is the place where popular questions and answers (if available) of WoeUSB belongs.  
Feel free to add new questions here, people passing by may help answering it 👍 

## WoeUSB Itself
### Why "Woe"?
For anyone that curious about the usage of "Woe", here's the idea from the GNU Coding Standard:

> If you do support Windows, please do not abbreviate it as “win”. 
> In hacker terminology, calling something a “win” is a form of praise. 
> You’re free to praise Microsoft Windows on your own if you want, 
> but please don’t do this in GNU packages. Instead of 
> abbreviating “Windows” to “win”, you can write it in full or 
> abbreviate it to “woe” or “w”.

Source: https://www.gnu.org/prep/standards/html_node/System-Portability.html

Aside from that, there are not many practical reasons for the term choice, it's just the first alternative that comes into my(@Lin-Buo-Ren) mind as I read that passage a while ago.  So it's pretty much left free for imagination ;).

### Is WoeUSB compatible with Mac OS/MS Windows/DOS/etc.?
**No.**  WoeUSB relies on sysfs filesystem and other features that only provided by the Linux kernel, so as of now it is not compatible with non-Linuxes.

### Is WoeUSB compatible with Windows Subsystem for Linux?
**Not likely.**  WoeUSB relies on low-level access to the hardware devices directly connected to the Linux system, it can't handle ones that connected to the Windows host.

It may be possible to use WoeUSB via WSL2 if the target device is connected into the WSL VM via the USB passthrough feature, but it isn't tested nor guaranteed.

### Why not just using `dd` or `cp`?
**Windows Installation Disk Images aren't Hybrid ISOs**, thus they won't make USB storage bootable if it is rawly-written.

## Using WoeUSB
### Why does WoeUSB can't find my external usb drive after I use the "eject" button in FileManager etc. to unmount its filesystems?
It probably detaches the *entire* USB device instead of just unmounting the filesystems, use `umount /dev/sdXN` command(requires root access) or `udisksctl unmount --block-device /dev/sdXN` command in terminal instead.

If you prefer GUI, the "stop" button in the GNOME "Disks" application can help.

### Why does my system become unresponsive(/music playback becomes choppy) during the file copy process?

This is due to a kernel bug, refer [cp - Why is my PC freezing while I'm copying a file to a pendrive? - Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/107703/why-is-my-pc-freezing-while-im-copying-a-file-to-a-pendrive) for possible workaround.

### Why does the drive preparation took so long when the --target-filesystem is set to NTFS?

Due to the filesystem design and the poor I/O performance of cheap USB keys, it will take an absurdly long time to prepare the drive (especially the `Installing for i386-pc platform.` part).  Please allow at most 2 hours before bailing out.

Time reference: For Transcend 790 Series 64GB it took:

```
real    22m6.645s
user    0m5.357s
sys     0m13.903s
```

Most of the time is used to wait for the I/O operation to finish, instead of actually doing stuff.

## USB successfully created but still can't boot
### My Windows 7 installation media failed to boot with error regarding to SecureBoot
The EFI bootloader provided by Windows 7 **isn't signed** so it won't be trusted by SecureBoot.  You have to disable SecureBoot to boot this disk

### My USB is not listed in the boot device selection menu(Legacy PC booting(CSM))
Some buggy BIOSes will ignore devices with no partition boot flag toggled, please try the `--workaround-bios-boot-flag` option to see if it solves the problem.

Refer [Legacy boot fail when no primary partition is set bootable\[FIRMWARE BUG\] · Issue #97 · slacka/WoeUSB](https://github.com/slacka/WoeUSB/issues/97) for more info.

Please do complain to the motherboard manufacturer about this issue.

### My Device Won't Boot because the Boot/Active Flag is Not Set by WoeUSB
**This is NOT WoeUSB's bug but your PC's motherboard's firmware's bug**, the BIOS specification never instructs the firmware to check the boot flag and GNU GRUB doesn't rely on it to boot as well.

Refer [BIOS - Wikipedia](https://en.wikipedia.org/wiki/BIOS):

> Note well that the BIOS does not interpret or process the contents of the boot sector other than to possibly check for the boot sector signature in the last two bytes; all interpretation of data structures like MBR partition tables and so-called BIOS Parameter Blocks is done by the boot program in the boot sector itself or by other programs loaded through the boot process and is beyond the scope of BIOS. Nothing about BIOS predicates these data structures or impedes their replacement or improvement.

An workaround option(`--workaround-bios-boot-flag`) as been implemented to `woeusb` to make these buggy firmware happy, *this is NOT enabled by default to let the users know their firmware is buggy and should complain to the OEMs that ship them*.

## Comparison with Other Counterparts
### Is WoeUSB faster than [Rufus](https://rufus.akeo.ie/)?
Probably not.  Rufus is quite focused on the performance of installation and that WoeUSB isn't quite efficient in the data copying algorithm.

Feel free to send patches to make WoeUSB faster.

## About the development

### What USB storage product do you use in developing WoeUSB

I use [Transcend JetFlash 790 Series](https://us.transcend-info.com/Products/No-610) 64GB model for most of the testing due to its cheap price and (to a degree) honesty in showing its read & write speeds on the packaging