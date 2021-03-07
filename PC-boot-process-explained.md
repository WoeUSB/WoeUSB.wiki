> NOTE: This is currently an unfinished article stub to be expanded

This page explains the overall boot process of WoeUSB-prepared medium on a legacy/modern PC(BIOS/UEFI).

## Hardware initialization phase(motherboard firmware)

After the system received the power-on signal, the hardware initialization phase began.  The board firmware(code programmed into the hardware to support its functionalities) starts to initialize various parts of the hardware(RAM, CPU, various peripherals).  It may do some checks to make sure the hardware functions properly(POST) in this phase.

## Selecting a bootable medium

After hardware initialization, the motherboard firmware will detect which medium(hard disk drives, optical disk drives, USB storage devices, and even an Ethernet interface) contains a valid bootstrapping code to continue the boot process.  It has a preset/customizable priority list that determines which medium has the priority, if one medium does not contain valid bootstrapping code the motherboard firmware checks the next one in the list.

If it is supported by the firmware, the selection process may be overridden by a specific keystroke/hardware switch during the hardware initialization phase.  In this case, the firmware may present a menu of boot medium candidates for the user to choose from, and continue the boot process with the selected medium.

## The Legacy PC boot model(a.k.a. BIOS)

In this model, the firmware loads the first 512 bytes of the boot medium, namely the Master Boot Record(MBR).

The first 466 bytes of the Master Boot Record contains the GNU GRUB bootloader's stage 1 bootstrapping code(boot.img) to chain-load its stage 2 bootstrapping code(core.img) which locates in _the gap between the Master Boot Record and the first disk partition_.  The stage 2 bootstrapping code then locates a hardcoded address of the stage 3 bootloader which is contained in a partition that contains the GNU GRUB installation prefix directory(which is /boot/grub(2) of regular GNU+Linux operating systems, and `grub` subdirectory in the WoeUSB created
"target filesystem" in `device` prepare mode or user-specified partition's filesystem in the `partition` prepare mode).

## The Modern PC boot model(a.k.a. UEFI)

## In the rest of the GNU GRUB bootloader

## In the Microsoft Windows bootlaoder

## The Windows kernel

## The rest of the Windows operating system and OS installer/PE

## References
