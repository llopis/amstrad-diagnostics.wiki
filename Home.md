Welcome to the amstrad-diagnostics wiki!

## Release binaries
There are four different binaries in a release package:
* **AmstradDiagLower.rom** - Runs as lower ROM from ROM boards that allow lower ROM replacement (Dandanator, X-Mem) or burned on an EPROM and replacing the Amstrad ROM IC.
* **AmstradDiagUpper.rom** - Runs as an upper ROM from most ROM boards (M4, X-Mem, etc).
* **AmstradDiag.cpr** - Cartridge image to run the tests from a cartridge or a cartridge emulator (C4CPC).
* **AmstradDiag.dsk** - Disk image to run the tests from BASIC.


## Tests

### Lower RAM
When the diagnostics ROM starts, it does a test of the lower RAM. You may see some flashing on the screen while that's happening. If it passes, it presents the test menu. Otherwise you'll get a screen like this:

![image](https://raw.githubusercontent.com/llopis/amstrad-diagnostics/main/images/LowerRAMFailure.png)

Each bar corresponds to one data bit. Green bars mean that bit passed all the tests, red bars that it failed. Usually each bit corresponds to a different RAM IC, so that tells you which ones need replacing.

TODO: IC table

### Upper RAM
The diagnostics program tries to find all available upper RAM up to 512KB. It displays graphically the different banks and blocks and performs a test on them to make sure the memory works correctly.

![image](https://raw.githubusercontent.com/llopis/amstrad-diagnostics/main/images/UpperRAMTest.gif)

If an error is detected, the failing bits are listed so you can find the ICs that could be causing that.

![image](https://raw.githubusercontent.com/llopis/amstrad-diagnostics/main/images/UpperRAMFailure.png)

TODO: IC table

The program also checks if the "C3" memory configuration is supported with that upper RAM (some expansion don't support it correctly).

### ROM Tests
The program will access the system ROMs and make sure they match known ones. This is useful to detect if there's a corrupt ROM preventing the system from working correctly.

![image](https://raw.githubusercontent.com/llopis/amstrad-diagnostics/main/images/ROMTest.png)

### Keyboard Test
This is an interactive tool to help you test the keyboard. Press all the keys to make sure all keys are working correctly.

![image](https://raw.githubusercontent.com/llopis/amstrad-diagnostics/main/images/KeyboardTest.gif)

### System Info
Right now only CRT controller type is printed.

![image](https://raw.githubusercontent.com/llopis/amstrad-diagnostics/main/images/SystemInformation.png)


## TODO
* Better RAM tests
* Detect addressing problems vs bit problems
* Identify ROMs in more languages
* Different IC numbers if detecting CRTC 4?
* Sound tests
* Disk controller tests
* Soak test

