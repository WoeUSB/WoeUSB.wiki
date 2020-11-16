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

Aside from that there's not much practical reasons for the term choice, it's just the first alternative that come in my(@Lin-Buo-Ren) mind as I read that passage a while ago.  So it's pretty much left free for imagination ;).

### Is WoeUSB compatible with Mac OS/MS Windows/DOS/etc.?
**No.**  WoeUSB relies on sysfs filesystem and other features that only provided by the Linux kernel, so as of now it is not compatible with non-Linuxes.

You're free to run WoeUSB in a Linux virtual machine, or a live system, as of now platform portability of WoeUSB is a low priority and may probably never happen.

### Why not just using `dd` or `cp`?
**Windows Installation Disk Images aren't Hybrid ISOs**, thus they won't make USB storage bootable if it is rawly-written.

## Building woeUSB
### The build failed with `/usr/bin/install: target '<fraction of directory name>/debian/<...>' is not a directory` and `Makefile:<lineno.>: recipe for target 'install-binPROGRAMS' failed`
Currently due to build system's restriction build will likely fail if the **path of the source code contains spaces or single quotes**, Refer issue #84 for more info.

### The build failed with `mk-build-deps: warning: debian/changelog(l1): version '@@WOEUSB_VERSION@@' is invalid: version number does not start with digit`
You haven't properly set the application version, refer https://github.com/slacka/WoeUSB#setting-the-application-version-string for more info.

## Using WoeUSB
### Why does WoeUSB can't find my external usb drive after I use the "eject" button in FileManager etc. to unmount its filesystems?
It probably detaches the *entire* USB device instead of just unmounting the filesystems, use `umount /dev/sdXN` command(requires root access) or `udisksctl unmount --block-device /dev/sdXN` command in terminal instead.

If you prefer GUI, the "stop" button in the GNOME "Disks" application can help.

### Why does my system become unresponsive(/music playback becomes choppy) during the file copy process?

This is due to a kernel bug, refer [cp - Why is my PC freezing while I'm copying a file to a pendrive? - Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/107703/why-is-my-pc-freezing-while-im-copying-a-file-to-a-pendrive) for possible workaround.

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