# Third-party notices

## ZX Spectrum firmware

The emulator includes a 16 KiB firmware image in `SpectrumPC/SpectrumPC/Hardware/ROM.cs`. The original ZX Spectrum firmware is copyrighted material originating from Sinclair Research.

Amstrad historically granted permission to redistribute its copyrighted Spectrum ROM material with emulators while retaining copyright. The conditions stated by Cliff Lawson on 31 August 1999 require preserving copyright messages and not charging for the ROM code itself.

The firmware is not public domain and is not covered by any license that may subsequently be adopted for the emulator's own source code.

References:
- [Archived Amstrad ROM permission statement](https://github.com/rpmfusion/fuse-emulator-roms/blob/master/rom-distribution.txt)
- [Debian FBZX distribution notice](https://sources.debian.org/src/fbzx/3.1.0-1/AMSTRAD)

The exact embedded image's provenance and checksum, and the current rights holder's position, have not yet been independently verified. This notice records the historical permission rather than certifying the image's legal status.

## Z80 instruction implementation

The maintainer studied multiple publicly available emulator implementations on GitHub, including possibly C-based code, while substantially reworking the Z80 instruction implementation in C#. According to the maintainer, the memory, sound, screen and keyboard implementations and overall project architecture were independently developed. The exact upstream source and applicable license have not been identified. No claim of exclusively original authorship or completed license clearance is made for the instruction implementation. Any applicable third-party rights and license obligations remain in effect.

## Other components

The Windows frontend uses NAudio 2.1.0. Dependencies retain their respective licenses. A complete dependency, source provenance and graphical asset review is pending.

Commercial game images are not included in the current master tree. Users should load only files they are entitled to use.
