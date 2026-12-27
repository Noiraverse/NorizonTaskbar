# Norizon Taskbar

A taskbar and dock for your desktop. It is the bar of [Norizon Desktop](https://github.com/Noiraverse/NorizonDE) as a program of its own, written in [Noira](https://github.com/Noiraverse/Noira). It runs on Windows, next to the taskbar that is there already. You don't need anything else from Norizon to use it.

![The three shapes of the bar: a straight line, a floating dock and a curve, each with a cat looking over it](assets/bars.png)

**Status:** an early version. It has only run on one PC with Windows 11, with the taskbar at the left side of the screen.

## What it does

| Mouse | What happens |
|---|---|
| Click on the cat | Opens the Start menu of Windows |
| Click on a window | Brings it to the front, or minimizes it when it is there already |
| Middle click on a window | Closes it |
| Click on a program in the dock | Starts it, or brings its window to the front. Another click goes to its next window, or minimizes the only one |
| Right click on a program in the dock | Opens another window, keeps the program in the dock or takes it out, and closes its windows |
| Right click anywhere else on the bar | Chooses between the straight bar, the floating dock and the curved bar, or closes the bar |

Maximized windows end above the bar while it is open. When you close it, they get that room back. A window that fills the whole screen, such as a film, covers the bar.

Norizon Taskbar doesn't hide or change the taskbar of Windows, and it doesn't start by itself when you log in. Your choices are in the folder `%APPDATA%\norizon-desktop`: the shape in the file `bar`, and the programs that stay in the dock in the file `dock`, one in each line.

## What is missing

- It is only on the first screen.
- It has no icons next to the clock, no sound, network or battery, and no number of new messages on a program.
- The menu with all programs that Norizon Desktop has. The cat opens the one of Windows instead.
- Nothing blurs what is behind the bar.
- When Explorer restarts, other windows can cover the place of the bar until you close it and open it again.
- Nobody has tested yet whether Windows gives the room back right away when the bar crashes or is ended in the Task Manager.
- Linux and Mac. The bar itself is in `src` and works the same on every system. What only Windows has is in `windows`, and another system needs a folder like it.

## Build it

You need Windows, git, and [Noira](https://github.com/Noiraverse/Noira) 0.3.59 or newer as `noira`:

```powershell
noira run build.na
build\NorizonTaskbar\NorizonTaskbar.exe
```

`noira run build.na test` runs the tests. The build gets the code that draws the bar from NorizonDE and [Noice](https://github.com/Noiraverse/Noice) from GitHub, each in a fixed version. The program needs neither of them to run, only the files next to it.

## What comes from others

All code here is Noira. The program calls Windows itself through its usual libraries, and the build uses `git` and `xcopy`.

| Part | License | Where |
|---|---|---|
| [Inter](https://rsms.me/inter/), the font | SIL Open Font License 1.1 | `assets/Inter-LICENSE.txt` |
| Noice and Noira, and the smaller parts in them | Apache 2.0 and others | `Noice-NOTICES.txt`, which the build puts next to the program |
| The drawing code of NorizonDE | Apache 2.0 | Its [LICENSE](https://github.com/Noiraverse/NorizonDE/blob/main/LICENSE) |

The license of Norizon Taskbar itself isn't chosen yet.
