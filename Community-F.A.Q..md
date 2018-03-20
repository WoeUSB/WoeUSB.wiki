This is the place where questions and answers (if available) are yet included in the officially distributed F.A.Q..  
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

There's not much practical reasons for the term choice, it's just the first alternative that come in my(@Lin-Buo-Ren) mind as I read that passage a while ago.  So it's pretty much left free for imagination ;).

### Is WoeUSB Compatible with Mac OS/MS Windows/DOS/etc.?
**No.**  WoeUSB relies on sysfs filesystem and other features that only provided by the Linux kernel, so as of now it is not compatible with non-Linuxes.

You're free to run WoeUSB in a Linux virtual machine, or a live system, as of now platform portability of WoeUSB is a low priority and may probably never happen.

### Why Not Just Using `dd` or `cp`?
**Windows Installation Disk Images aren't Hybrid ISOs**, thus they won't make USB storage bootable if it is rawly-written.

## Building WoeUSB
### The build failed with `/usr/bin/install: target '<fraction of directory name>/debian/<...>' is not a directory` and `Makefile:<lineno.>: recipe for target 'install-binPROGRAMS' failed`
Currently due to build system's restriction build will likely fail if the **path of the source code contains spaces or single quotes**, Refer issue #84 for more info.

## Creating Bootable Windows Media
### Why does WoeUSB can't find my external usb drive after I use the "eject" button in FileManager etc. to unmount its filesystems?
It probably detaches the *entire* USB device instead of just unmounting the filesystems, use `umount /dev/sdXN` command(requires root access) or `udisksctl unmount --block-device /dev/sdXN` command in terminal instead.

If you prefer GUI, the "stop" button in GNOME Disks can help.

## USB successfully created but still can't boot
### My Windows 7 installation media failed to boot with error regarding to SecureBoot
The EFI bootloader provided by Windows 7 **isn't signed** so it won't be trusted by SecureBoot.  You have to disable SecureBoot to boot this disk

### My USB is not listed in the boot device selection menu(Legacy PC booting(CSM))
Some buggy BIOSes will ignore devices with no partition boot flag toggled, please try the `--workaround-bios-boot-flag` option to see if it solves the problem.

Refer [Legacy boot fail when no primary partition is set bootable\[FIRMWARE BUG\] · Issue #97 · slacka/WoeUSB](https://github.com/slacka/WoeUSB/issues/97) for more info.

Please do complain to the motherboard manufacturer about this issue.

## Comparison with Other Counterparts
### Is WoeUSB faster than [Rufus](https://rufus.akeo.ie/)?
Probably not.  Rufus is quite focused on the performance of installation and that WoeUSB isn't quite efficient in the data copying algorithm.

Feel free to send patches to make WoeUSB faster.