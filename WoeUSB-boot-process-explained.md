> NOTE: This is currently an unfinished article stub to be expanded

This page explains the overall boot process of WoeUSB-prepared medium on a legacy/modern PC(BIOS/UEFI).

This article is made in the hope of letting the WoeUSB users understand the underlying "magic" that makes WoeUSB useful without dig deep into the implementation, and maybe help them to troubleshoot problems easier.  It is not error-free nor extensive in details and does not attempt to describe the entire boot processes that are out of WoeUSB's scope.

## Hardware initialization phase(mainboard firmware)

After the system received the power-on signal, the hardware initialization phase began.  The mainboard firmware(code programmed into the mainboard hardware to support its functionalities) starts to initialize various parts of the hardware(RAM, CPU, various peripherals).  It may do some checks to make sure the hardware functions properly(POST) in this phase.

## Selecting a bootable medium

After hardware initialization, the motherboard firmware will detect which medium(hard disk drives, optical disk drives, USB storage devices, and even an Ethernet interface) contains a valid bootstrapping code to continue the boot process.  It has a preset/customizable priority list that determines which medium has the priority, if one medium does not contain valid bootstrapping code the motherboard firmware checks the next one in the list.

If it is supported by the firmware, the selection process may be overridden by a specific keystroke/hardware switch during the hardware initialization phase.  In this case, the firmware may present a menu of boot medium candidates for the user to choose from, and continue the boot process with the selected medium.

## From the mainboard firmware to the bootloader

This section describes the process where the control is passed from the mainboard firmware to the specific bootloaders and is split into different models based on the implementation of the mainboard firmware architectures.

### The Legacy PC boot model(a.k.a. BIOS)

In this model, the firmware loads the first 512 bytes of the boot medium, namely the Master Boot Record(MBR).

The first 466 bytes of the Master Boot Record contains the GNU GRUB bootloader's stage 1 bootstrapping code(boot.img) to chain-load its stage 2 bootstrapping code(core.img) which locates ***in the gap between the Master Boot Record and the first disk partition***.

The stage 2 bootstrapping code then locates a hardcoded address of the stage 3 bootloader, which is contained in a partition that contains the GNU GRUB installation prefix directory(which is /boot/grub(2) of regular GNU+Linux operating systems, and `grub` subdirectory in the WoeUSB created "target filesystem" in `device` prepare mode or user-specified partition's filesystem in the `partition` prepare mode), and loads the rest of the GNU GRUB bootloader.

The rest of the GNU GRUB bootloader again, do some initialization and loads the embedded boot script to chain-load [the Microsoft Windows bootloader(/bootmgr)](#in-the-microsoft-windows-bootloader).

### The Modern PC boot model(a.k.a. UEFI)

T.B.A.

## In the Microsoft Windows bootloader

T.B.A.

## The Windows kernel

T.B.A.

## The rest of the Windows operating system and OS installer/PE

T.B.A.

## References

* [GRUB - ArchWiki](https://wiki.archlinux.org/index.php/GRUB)
