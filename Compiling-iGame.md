## Platforms
iGame can be compiled using VBCC on the following platforms:
- AmigaOS 3.x
- Linux
- Windows
- MacOS (not tested, but should work in the same way as Linux)

## Compiler
iGame can be compiled using **VBCC**.
You can get VBCC for one of the supported platforms, from the official website: http://www.compilers.de/vbcc.html
- The latest **AmigaOS** binaries are available here: http://sun.hasenbraten.de/vbcc/
- A **Windows** installer, which includes the NDK3.9, is available here: http://eab.abime.net/showthread.php?t=83113&highlight=VBCC
- A **Linux** package which includes binaries and include files is available here: http://winterland.no-ip.org/2014/07/12/vbcc-cross-compiler/

Alternatively, you can always compile VBCC from source yourself to have the latest version. There are a couple of guides for that here:
- For Linux or Mac: https://blitterstudio.com/setting-up-an-amiga-cross-compiler/
- For Windows: https://blitterstudio.com/setting-up-an-amiga-cross-compiler-windows/

## Includes
You need to have a few requirements in place, regardless of platform:
- MUI dev package (http://aminet.net/package/dev/mui/mui38dev)
- MCC GuiGfx (http://aminet.net/package/dev/mui/MCC_Guigfx)
- MCC TextEditor (currently http://aminet.net/package/dev/mui/MCC_TextEditor-15.50)
- NDK 3.9

The Makefiles reference those in some pre-defined paths. Please edit those paths accordingly for your environment.

## Targets
Currently, these are the available compile targets included in the Makefiles:
- AmigaOS 68000
- AmigaOS 68030
- AmigaOS 68040
- AmigaOS 68060
- MorphOS

## Compiling iGame
The steps to compile iGame are very similar, but each platform has a few differences. These are documented below

### AmigaOS
- You will need VBCC installed and in the PATH. You should be able to type `vc` and get a response in the Shell.
- Use `Makefile.amigaos`.
- The Makefile assumes that the necessary Includes are located under `Devkits:sdk/classic`. Please edit these paths as needed for your environment.

To compile under AmigaOS, copy the contents of this repo to a directory, open a shell in that directory and run:

`make -f Makefile.amigaos` - for the generic 68000 version

`make -f Makefile.amigaos iGame.030` - for the 030 version

`make -f Makefile.amigaos iGame.040` - for the 040 version

`make -f Makefile.amigaos iGame.060` - for the 060 version

`make -f Makefile.amigaos iGame.MOS` - for the MorphOS version

The generated binary will be named `iGame` (for the default 68000 version) or `iGame.XXX` (where `XXX` is the flavor you selected), in the current directory.

You can also run `make -f Makefile.amigaos clean` to delete previously generated objects and binaries.

### Windows
- You will need VBCC installed and available in the PATH. You should be able to open up a Command Prompt or Powershell window, type `vc` and get a response. If you used the recommended Installer above, this should already be done for you.
- Use `Makefile.Windows.mak`
- The makefile assumes that the necessary includes are located under `D:\vbcc\`. Please edit these paths as needed for your environment.

To compile under Windows, clone this repo locally, open a Command Prompt or Powershell window there and run:

`make -f Makefile.Windows.mak` - for the generic 68000 version

`make -f Makefile.Windows.mak iGame.030` - for the 030 version

`make -f Makefile.Windows.mak iGame.040` - for the 040 version

`make -f Makefile.Windows.mak iGame.060` - for the 060 version

`make -f Makefile.Windows.mak iGame.MOS` - for the MorphOS version

The generated binary will be named `iGame` (for the default 68000 version) or `iGame.XXX` (where `XXX` is the flavor you selected), in the current directory.

You can also run `make -f Makefile.Windows.mak clean` to delete previously generated objects and binaries.

### Linux / MacOS
- You will need VBCC installed and in the PATH. You should be able to open a shell prompt, run `vc` and get a response.
- Use `Makefile.linux`
- The makefile assumes that the necessary includes are located under `/opt/vbcc/includes_and_libs/`. Please edit these paths as needed for your environment.

To compile under Linux or MacOS, clone this repo locally, open a shell prompt and run:

`make -f Makefile.linux` - for the generic 68000 version

`make -f Makefile.linux iGame.030` - for the 030 version

`make -f Makefile.linux iGame.040` - for the 040 version

`make -f Makefile.linux iGame.060` - for the 060 version

`make -f Makefile.linux iGame.MOS` - for the MorphOS version

The generated binary will be named `iGame` (for the default 68000 version) or `iGame.XXX` (where `XXX` is the flavor you selected), in the current directory.

You can also run `make -f Makefile.linux clean` to delete previously generated objects and binaries.