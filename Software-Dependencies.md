## Runtime Dependencies
The following is the software that is required for WoeUSB's runtime operation:

### [dosfstools: dosfstools consists of the programs mkfs.fat, fsck.fat and fatlabel to create, check and label file systems of the FAT family.](https://github.com/dosfstools/dosfstools)
For creating FAT filesystem in `--device` creation method

### [GNU Bash](https://www.gnu.org/software/bash/)
The interpreter for the core program, refer [Compatibility](https://github.com/slacka/WoeUSB/wiki/Compatibility#gnu-bash) page for further requirements.

### [GNU Core Utilities(Coreutils)](https://www.gnu.org/software/coreutils/coreutils.html)
Core shell functionalities.

### [GNU Findutils](https://www.gnu.org/software/findutils/)
For case-insensitive path existence checking used in `workaround_support_windows_7_uefi_boot`

### [GNU Grep](https://www.gnu.org/software/grep/)
For command output data pattern matching

### [GNU GRUB](https://www.gnu.org/software/grub/)
Only the parts that's required for legacy PC booting is required

### [GNU Parted](https://www.gnu.org/software/parted/)
For creating partition table and partitions in target device

### [GNU util-linux](https://github.com/karelzak/util-linux)
* Used `wipefs` utility to clear existing partition table and partition signatures

### [GNU Wget](https://www.gnu.org/software/wget/)
For downloading Rufus's UEFI:NTFS partition

### [NTFS-3G](https://www.tuxera.com/community/open-source-ntfs-3g/)
For creating NTFS filesystem in `--device` creation method

### [P7ZIP](http://p7zip.sourceforge.net/)
For extracting EFI bootloader from Windows 7 installation media for EFI booting support

### [polkit](https://www.freedesktop.org/wiki/Software/polkit/)
For calling `woeusb` as root from `woeusbgui`

## Development Dependencies
T.B.A.

## Localization Dependencies
T.B.A.
