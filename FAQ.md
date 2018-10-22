ZX Spectrum Diagnostics
=======================

By Brendan Alford (brendanalford@eircom.net)

_This documentation is in the process of being updated for the release of v0.37._

# Frequently Asked Questions

[How do I load zx-diagnostics on a Retroleum SMART Card?](https://github.com/brendanalford/zx-diagnostics/wiki/FAQ#how-do-i-load-zx-diagnostics-on-a-retroleum-smart-card)

[Why does the ROM test fail when running zx-diagnostics from ZXC3 or ZXC4 devices?](https://github.com/brendanalford/zx-diagnostics/wiki/FAQ#why-does-the-rom-test-fail-when-running-zx-diagnostics-from-zxc3-or-zxc4-devices)

[What are the limitations of the Spectranet and Tape versions of the diagnostics, respectively?](https://github.com/brendanalford/zx-diagnostics/wiki/FAQ#what-are-the-limitations-of-the-spectranet-and-tape-versions-of-the-diagnostics-respectively)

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

# What are the limitations of the Spectranet and Tape versions of the diagnostics, respectively?

The Spectranet and Tape test versions are limited by various factors, and only include the standard memory test as well as soak test functionality. The following features are not available on either:

* ULA tests
* Keyboard tests
* Test card (although the Spectranet tests display a test card on the machine under test when being run over a Telnet client and the lower RAM/Page 5 testing is complete).
* Memory browser

Additionally, the tape tests do not exhaustively test lower RAM between 24600 to 32767, due to the tape test code being loaded into this area. A checksum of the code is however conducted before running.