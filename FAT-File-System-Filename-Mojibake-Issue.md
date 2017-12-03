FAT filesystem suffers from garbled filenames as it is not an Unicode-aware specification(the unicode support is in fact a Microsoft hack applied on Windows 95 and later versions)

## TL;DR
Set `utf8=1`(and *ignore* `iocharset` and `codepage`) mount option whenever you want to mount a FAT filesystem, period.

## What is mojibake?
Refer the [Wikipedia article](https://en.wikipedia.org/wiki/Mojibake) written by Feigenbaum et. al.:

> Mojibake (文字化け) (IPA: [mod͡ʑibake]; lit. "character transformation"), from the Japanese 文字 (moji) "character" + 化け (bake, pronounced "bah-keh") "transform", is the garbled text that is the result of text being decoded using an unintended character encoding.

Here's a screenshot that depicts this issue:

![Issue Reproducing Screenshot](https://user-images.githubusercontent.com/13408130/32019017-5a2a0bec-b9fe-11e7-87e5-ffc13ffb075c.png)

## Character Encoding Used in Filenames According to FAT Specification
### Short File Name(id. est. 8.3 filename)
System codepage dependent. For English (US) version of Windows, [code page 437](https://en.wikipedia.org/wiki/Code_page_437) is used; for Chinese (Traditional, Taiwan) version of Windows [code page 950](https://en.wikipedia.org/wiki/Code_page_950) is used, which people refer to as "Big5" nowadays (but technically not the same as code page 950 is a superset of original Big5).

### Long File Name(LFN)
UCS-2 which is essentially UTF-16LE

## Related Linux FAT Filesystem Mount Options
### codepage=###
	codepage=###  -- Sets the codepage number for converting to shortname
		 	characters on FAT filesystem.
		 	By default, FAT_DEFAULT_CODEPAGE setting is used.

* The proper value is probably depend on the codepage user primary uses, which for Taiwanese users is `950`.  **Due to the fact that we don't use short file name nowadays we shouldn't set it to any value anyway**
* **This shouldn't related to the mojibake issue at all as we now already uses Long File Name(LFN)**, this probably only affects to old systems that only recognize short file names

### iocharset=\<name\>
	iocharset=<name> -- Character set to use for converting between the
			encoding is used for user visible filename and 16 bit
			Unicode characters. Long filenames are stored on disk
			in Unicode format, but Unix for the most part doesn't
			know how to deal with Unicode.
			By default, FAT_DEFAULT_IOCHARSET setting is used.

			There is also an option of doing UTF-8 translations
			with the utf8 option.

			NOTE: "iocharset=utf8" is not recommended. If unsure,
			you should consider the following option instead.

* This option affects the filename string that kernel passes to and from(?) the userspace.  The proper value is the Linux system's encoding, which is in nowadays only UTF-8, **don't set this to utf-8, use the following `utf8` option instead**.  This option's functionality is only for legacy Linux system that don't use UTF-8 as encoding.

### utf8=\<bool\>
	utf8=<bool>   -- UTF-8 is the filesystem safe version of Unicode that
			is used by the console.  It can be enabled for the
			filesystem with this option. If 'uni_xlate' gets set,
			UTF-8 gets disabled.

* Probably a better `iocharset=utf8` implementation
* **This is probably the only filesystem option that should, and must be specified, with value set to `1`, `true` or even just specify `utf8` option name without specify the value **

## Analysis
The mojibake issue is probably due to currently we don't use utf8 option to mount the target filesystem and kernel space filesystem driver by default assumes that the iocharset is `iso8859-1` and erroneously converts the UTF-8 filename passed from userspace to UCS-2 as if it is `iso8859-1`, thus causes the issue.

## Fix
Set `utf8=1` mount option when mounting the target filesystem.  The fix for WoeUSB is in [commit b55291e258f169ed254e9693c8e00eded7bbdac2](https://github.com/slacka/WoeUSB/commit/b55291e258f169ed254e9693c8e00eded7bbdac2)

![bug fixed screenshot](https://user-images.githubusercontent.com/13408130/32065895-a1586b64-bab0-11e7-8e3f-31eaa36c036c.png)

## Related Issues
* [Wrong encoding for cyrillic symbols · Issue #135 · slacka/WoeUSB](https://github.com/slacka/WoeUSB/issues/135)

## Related Resources
* [Universal online Cyrillic decoder - recover your texts](https://2cyr.com/decode/)
* [10.4.2. Microsoft: FAT and NTFS filesystems — 10. Operating systems — Programming with Unicode](https://unicodebook.readthedocs.io/operating_systems.html#microsoft-fat-and-ntfs-filesystems)