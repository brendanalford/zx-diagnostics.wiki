By Brendan Alford (brendanalford@eircom.net)

_This documentation is in the process of being updated for the release of v0.37._

# Introduction 

If you suspect an issue with the ROM code on your Spectrum, but the machine is otherwise working, you can use the ROM checker utility to verify its correctness. This utility simply runs the same ROM checksum code as found in the main diagnostics to do so, but additionally will print checksum values if the ROM code is corrupt or unrecognized. If the ROM code is valid but is a version not currently supported by zx-diagnostics, these can then be sent to me for inclusion in the next release.

They are provided in .TAP file format to be loaded directly via an app like TapDancer, Speccy Tape, Tapir etc., or for use with a DivMMC or similar device. The TAP image can be found in the release package [here](https://github.com/brendanalford/zx-diagnostics/releases/download/v0.36/Release-v0.36.zip), in the ROMCheck folder.

# How to Build

The test tool is structured such that it can be built using the sjasmplus assembler.
Assuming sjasmplus is on your path, all that needs to be done is to run the build.bat 
batch file which will build the diagnostic program, which will be named 'romcheck.tap'.
romcheck.sjasm is the project file for the assembler if modifications need to be made, 
in this case some familiarity with the tools must be assumed.

# How to Use

Load the tape image to the machine via whatever means available (audio from PC/Phone, real tape, DivMMC etc). The program will autostart, and after a few seconds the machine type will be displayed on screen (if the checksums match a known machine model) or the checksum for each individual ROM (these will be four duplicates on a 48K system, and duplicated twice on a 128 or grey +2 system).
