<p align="center"><img src="assets/logo/norizon_taskbar_logo.png" alt="Norizon Taskbar logo: a cream cat looking over a grey taskbar with four programs on it" width="280"></p>

# Norizon Taskbar: a taskbar and dock for Windows 11

Norizon Taskbar shows your open windows, the clock, the sound and the battery at the bottom of each screen, with a cat that opens the Start menu. It can be a straight bar, a floating dock or a curve.

![The three shapes: a straight bar, a floating dock and a curved bar, each with a cat looking over it](assets/bars.png)

**Status:** an early version without a download yet. It runs beside the taskbar of Windows and doesn't hide or replace it. It has only run on one PC, with one screen and the taskbar of Windows at the left side.

## What it does

| Mouse | What happens |
|---|---|
| Click on the cat | Opens the Start menu of Windows |
| Click on a window | Brings it to the front, or minimizes it when it is there already |
| Middle click on a window | Closes it |
| Click on a program in the dock | Starts it, or brings its window to the front. Another click goes to its next window, or minimizes the only one |
| Right click on a program in the dock | Opens another window, keeps the program in the dock or takes it out, and closes its windows |
| Wheel over the sound | Changes how loud it is. A middle click switches the sound off and on |
| Click on the sound or the battery | Opens the quick settings of Windows |
| Right click anywhere else on the bar | Chooses the shape, or closes the bars on all screens |

Maximized windows end above the bar while it is open. When you close it, they get that room back. A window that fills the whole screen, such as a film, covers the bar.

It doesn't start by itself when you log in. Your choices are in the folder `%APPDATA%\norizon-desktop`: the shape in the file `bar`, and the programs that stay in the dock in the file `dock`, one in each line.

## What is missing

- The icons that programs put next to the clock. You find them on the taskbar of Windows.
- The state of the network, and the number of new messages on a program.
- A menu of its own with all programs.
- Nothing blurs what is behind the bar.
- When Explorer restarts, other windows can cover the place of the bar until you close it and open it again.
- Nobody has tried it with a second screen, on a laptop with a battery, or tested whether Windows gives the room back right away when the bar crashes.
- Linux and Mac. The bar itself is in `src` and works the same on every system. What only Windows has is in `windows`, and another system needs a folder like it.

## Build it

The code that draws the bar comes from the private [Norizon Desktop](https://github.com/Nolygon/NorizonDE) repository. You need access to it to build the taskbar. If you already have a copy, set `NORIZON_DE` to its folder.

You need Windows, git, and [Noira](https://github.com/Nolygon/Noira) 0.3.59 or newer as `noira`:

```powershell
noira run build.na
build\NorizonTaskbar\NorizonTaskbar.exe
```

`noira run build.na test` runs the tests. By default the build gets fixed versions of Norizon Desktop and [Noice](https://github.com/Nolygon/Noice), the library for windows and drawing, from GitHub. The program needs neither of them to run, only the files next to it.

All code here is Noira. The program calls Windows through its usual libraries, and the build uses `git` and `xcopy`.

## License

Norizon Taskbar is source-available: you can read the code, and use, change and share it for noncommercial purposes under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). Commercial use needs a separate license from [Khoa](https://github.com/kynthesis). Version 0.0.4 was published under the Apache License 2.0 and stays under it.

Required Notice: Copyright 2026 Khoa D. Vo (https://github.com/Nolygon/NorizonTaskbar)

A changed version needs a name of its own, and [NAMES.md](NAMES.md) says how you can use ours.

You can contribute too. [Contributing](CONTRIBUTING.md) explains how, and which agreement comes with it.

These parts come from others or from sibling projects and keep their own licenses:

| Part | License | Where |
|---|---|---|
| [Inter](https://rsms.me/inter/), the font | SIL Open Font License 1.1 | [assets/Inter-LICENSE.txt](assets/Inter-LICENSE.txt) |
| Noice and Noira, which end up in the program | Apache License 2.0 | `Noice-NOTICES.txt`, which the build puts next to the program |
| Smaller parts in Noice, such as the Ark Pixel font and data from Unicode | Several | `Noice-NOTICES.txt` too |

The icons of programs in the picture belong to their makers.
