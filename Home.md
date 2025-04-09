<div align="center">

# ![](https://rawcdn.githack.com/lin-ycv/EverythingCommandPalette/85bd13109b06544445a1d6552f99261988cd2a2a/EverythingCmdPal/Assets/EverythingPT.svg) Everything Command Palette Wiki

</div>

EverythingCommandPalette (ECP) is an extension for the program [PowerToys Command Palette (CmdPal)](https://learn.microsoft.com/en-us/windows/powertoys/command-palette/overview)  
ECP adds the ability to search the computer for files and folders using [Everything](https://www.voidtools.com/) inside CmdPal

## Prerequisites

The following programs needs to be installed and running to use ECP

- [PowerToys](https://learn.microsoft.com/en-us/windows/powertoys/install)
  - CmdPal is part of PT starting v0.90.0
- Everything [1.4](https://www.voidtools.com/downloads/) or [1.5a](https://www.voidtools.com/everything-1.5a/)
  - non-lite version of Everything required, lite does not support IPC
  - 1.5a is recommended as it provides more features
  - If you are using the normal release ECP, 1.5a requires you to [disable alpha instance](https://github.com/lin-ycv/EverythingPowerToys/issues/74#issuecomment-1925755705)
  - If you're using ECP3, the install tagged with SDK3, you **do not** need to disable alpha instance

## ECP Installation methods

1) [MS Store](https://apps.microsoft.com/detail/9N2DRHJ970D9)
    - [PowerToys](https://apps.microsoft.com/detail/xp89dcgq3k6vld) and [Everything](https://www.voidtools.com/downloads/) needs to be installed separately
2) [Chocolatey](https://chocolatey.org/install) : `choco install everythingcmdpal`
    - Chocolatey needs to be installed separately
    - Chocolatey package updates pretty fast
    - Only published x64, [not ARM64](https://github.com/chocolatey/choco/issues/1803)
    - Chocolately dependencies will only check for `Everything 1.4`
      > PowerToys: `choco install powertoys`
3) [Scoop](https://scoop.sh/) : `scoop bucket add extras | scoop install extras/everything-CmdPal`
    - Scoop needs to be installed separately
    - Scoop package updates pretty fast
    - Autodetects x64 or ARM64
    - Dependencies are only listed as suggestions, needs to be installed separately
      > PowerToys: `scoop bucket add extras | scoop install extras/powertoys`  
      > Everything: `scoop bucket add extras | scoop install extras/everything` OR `scoop bucket add versions | scoop install versions/everything-alpha`
4) [WinGet](https://github.com/microsoft/winget-cli/releases/latest) : `winget install lin-ycv.EverythingCmdPal`
    - WinGet comes preinstalled with Windows 11 and Windows 10 version 1809+
    - **WinGet package updates require review, newest version usually requires a few days after release before becoming available.**
    - PowerToys is listed as a dependency, but Everything needs to be installed seperately
      > Everything: `winget install voidtools.everything` OR `winget install voidtools.everything.alpha`
5) [App Package](https://github.com/lin-ycv/EverythingCommandPalette/releases/latest) (MSIX) :
    - [Powertoys](https://learn.microsoft.com/en-us/windows/powertoys/install) and [Everything](https://www.voidtools.com/downloads/) needs to be installed separately
    - Have both x64 and ARM64
      - If you're unsure whether to use x64 or ARM64, try x64 first.

## Plugin Features

For an explanation of all the features and settings of this plugin, please visit the [features page](https://github.com/lin-ycv/EverythingCommandPalette/wiki/Features)

## Support and Feedback

You can report bugs via [GitHub Issues](https://github.com/lin-ycv/EverythingCommandPalette/issues). Alternatively, if you're familiar with coding, you can address the bug yourself and submit a [Pull Request](https://github.com/lin-ycv/EverythingCommandPalette/pulls) with the fix.

For support or feedback, please utilize [GitHub Discussions](https://github.com/lin-ycv/EverythingCommandPalette/discussions).

## Developers and Contributors

If you want to contribute to this project, visit the [developer page](https://github.com/lin-ycv/EverythingCommandPalette/wiki/Developer) to get started.