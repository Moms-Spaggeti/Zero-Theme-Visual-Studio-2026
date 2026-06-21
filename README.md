# Zero

A minimal, low-contrast dark theme for **Visual Studio 2026** — built for long C/C++ and C# sessions with a deep blue-charcoal background and a calm, cohesive accent palette.

> This is a port of the original **Zero** theme by [AgitoReiKen](https://github.com/AgitoReiKen), updated to install and run on Visual Studio 2026. All original design credit goes to AgitoReiKen.

![Zero theme Icon](icon.png)

## Features

- Deep `#13161B` editor background that's easy on the eyes in low light
- Cohesive, low-saturation syntax palette — keywords, types, strings and numbers stay distinct without shouting
- Themed shell (title bar, tool windows, menus) to match the editor

## Color palette

| Role | Hex |
| --- | --- |
| Editor background | `#13161B` |
| Default text / identifiers | `#C8CCD2` |
| Keywords | `#5EABDF` |
| Types & functions | `#72ACC2` |
| Strings | `#9AA084` |
| Numbers | `#827AC5` |
| Comments | `#5B928C` |
| Preprocessor / macros | `#A88D82` |
| Punctuation / operators | `#9AA2AD` |
| Selection / accent | `#2A7195` |

## Installation

### From the VSIX

1. Download the latest `Zero.vsix` from the [Releases](../../releases) page.
2. Close Visual Studio.
3. Double-click `Zero.vsix` and complete the VSIX installer.
4. Launch Visual Studio, then select the theme via **Tools → Theme → Zero** (or **Tools → Options → Environment → General → Color theme → Zero**).

### Building from source

1. Open `VSIXProject2.sln` in Visual Studio 2026 with the **Visual Studio extension development** workload installed.
2. Restore NuGet packages and build in **Release**.
3. The packaged extension is produced at `bin\Release\Zero.vsix`.

> The theme ships as a pre-compiled `Zero.pkgdef` so it installs without depending on `VsixColorCompiler` at build time.


## Compatibility

- Visual Studio 2026 (18.x). Other recent versions may work but are untested.

## Credits & attribution

- **Original theme:** [AgitoReiKen](https://github.com/AgitoReiKen) — all original colors and design.
- **Visual Studio 2026 port:** maintained in this repository.

This repository only repackages the original theme for compatibility with Visual Studio 2026; it does not claim authorship of the original design. If you are the original author and would like changes to this attribution (or removal of the port), please open an issue.

## License

This port follows the license of the original Zero theme by AgitoReiKen. Please refer to the original project for licensing terms, and add a matching `LICENSE` file here before redistributing.

## Overview

![Zero Theme Preview](Screenshot.png)
