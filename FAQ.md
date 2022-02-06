ZX Spectrum Diagnostics
=======================

By Brendan Alford (brendan.alford@gmail.com)

# Frequently Asked Questions

[How do I tell which RAM chip has failed if I just get the attribute 'RAM FAIL' message?](https://github.com/brendanalford/zx-diagnostics/wiki/FAQ#how-do-i-tell-which-ram-chip-has-failed-if-i-just-get-the-attribute-ram-fail-message)

[How do I load zx-diagnostics on a Retroleum SMART Card?](https://github.com/brendanalford/zx-diagnostics/wiki/FAQ#how-do-i-load-zx-diagnostics-on-a-retroleum-smart-card)

[Why does the ROM test fail when running zx-diagnostics from ZXC3 or ZXC4 devices?](https://github.com/brendanalford/zx-diagnostics/wiki/FAQ#why-does-the-rom-test-fail-when-running-zx-diagnostics-from-zxc3-or-zxc4-devices)

[I'm running the +3E ROM set and the ROM check is failing](https://github.com/brendanalford/zx-diagnostics/wiki/FAQ#im-running-the-3e-rom-set-and-the-rom-check-is-failing)

[What are the limitations of the Spectranet and Tape versions of the diagnostics, respectively?](https://github.com/brendanalford/zx-diagnostics/wiki/FAQ#what-are-the-limitations-of-the-spectranet-and-tape-versions-of-the-diagnostics-respectively)

# How do I tell which RAM chip has failed if I just get the attribute 'RAM FAIL' message?

This information is contained within the Firmware page. A direct link to it may be found [here](https://github.com/brendanalford/zx-diagnostics/wiki/Firmware#lower-ram-testing).

# How do I load zx-diagnostics on a Retroleum SMART Card?

The procedure is as follows:

* Copy the testrom.bin file from the [release package](https://github.com/brendanalford/zx-diagnostics/releases/download/v0.37/Release-v0.37.zip) to the SD card.
* Connect SMART card to Spectrum and set DIP switches as follows (v1 only):
  * DIP 2 - ON (enables Flash write)
  * DIP 3 - OFF (disable boot to diagnostics)
  * For the v2 SMART card, simply set the switch on the rear to 'Norm'.
* Turn Spectrum on and either hit Space at boot screen (Snapload v1/v2) or hold down '0' (Snapload v3) to enter ROM select screen
* Press Enter as prompted to enter the ROM manager
* Select option 2 (Load ROM to a bank)
* Select Bank B (diagnostics are run from this bank when DIP 3 is set to ON)
* Select C to load from SD card
* Choose the testrom.bin file you copied to SD card earlier
* Wait for confirmation that the programming operation succeeded
* Power off, set DIP 2 to OFF and DIP 3 to ON (v1) or rear switch to 'Diag' (v2) to use zx-diagnostics without a keyboard attached.

# Why does the ROM test fail when running zx-diagnostics from ZXC3 or ZXC4 devices?

This is usually caused by a setting in the ZX ROM Cartridge Creator utility called 'Paging Locked' that is set for each ROM image. It needs to be set to 'None' so that zx-diagnostics can page in and out both its own ROM, and access 128K paging if running on 128K machines.

# I'm running the +3E ROM set and the ROM check is failing

Currently, the ROM check works by verifying that ROM 0 (the first of four 16K pages that can be paged into the +3 ROM address space) matches a known checksum, then using that signature to retrieve the expected checksums for the other three pages. 

The +3E ROM set has different images to support different types of mass storage device (8-bit IDE, MMC etc), and although these have different checksums in ROM pages 1 and 2, page 0 is identical across all versions. This gives the diagnostics no way to correctly determine what the checksums should be for a given ROM version. 

The 8-bit IDE version is the one currently supported and correctly recognised for versions 1.38 and 1.43, and the equivalent MMC versions will show up as a mismatch. This error can be safely ignored.

# What are the limitations of the Spectranet and Tape versions of the diagnostics, respectively?

The Spectranet and Tape test versions are limited by various factors, and only include the standard memory test as well as soak test functionality. The following features are not available on either:

* ULA tests
* Keyboard tests
* Test card (although the Spectranet tests display a test card on the machine under test when being run over a Telnet client and the lower RAM/Page 5 testing is complete).
* Memory browser

Additionally, the tape tests do not exhaustively test lower RAM between 24600 to 32767, due to the tape test code being loaded into this area. A checksum of the code is however conducted before running.