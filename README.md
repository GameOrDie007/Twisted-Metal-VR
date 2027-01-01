# Twisted Metal VR

![Twisted Metal VR](docs/images/header.jpg)

The 1996 PC game, fully decompiled and rebuilt in C, then brought into VR by Game Or Die. Sit in the car or fly behind
it, with the arena all around you. No headset? It plays on your monitor too, in widescreen at 60.

## What you need

- Windows 10 or 11, and for VR a PC VR headset (SteamVR, Virtual Desktop, Quest Link or any OpenXR runtime).
- The game runs on the PC. It does not install on a headset by itself.
- Your own copy of Twisted Metal for PC, the 1996 CD for Windows 95. It is not included.
  - The CD itself, or an image of it: .mds/.mdf, .cue/.bin, .ccd/.img or .iso. An .iso has no CD music.
  - The PlayStation version does not work.
  - If your disc is an edition this cannot run yet, Setup tells you.

## Install

**The easy way:** download **[Twisted Metal VR Installer.exe](https://github.com/GameOrDie007/Game-Or-Die-Installer/releases/latest/download/Twisted.Metal.VR.Installer.exe)**,
and double-click it. Press **UNWRAP IT** if it is still wrapped, then **INSTALL**.

Or by hand: download `Twisted-Metal-VR-1.0-PCVR.zip` from the [latest release](https://github.com/GameOrDie007/Twisted-Metal-VR/releases/latest), unzip it, and double-click `Setup.bat`.
Setup installs the game for you (no administrator) and looks for your disc in the CD drive and the usual places: your
Desktop, Documents and Downloads (OneDrive too), your Games folder and the top of each drive. If it does not find it, drag
the disc image onto the window. It makes a desktop shortcut and, if you want, a Steam library entry.

VR starts by itself when a headset is on.

The game's folder is portable: your saves and settings are kept inside it, so you can copy it to another drive or PC.
Updating keeps your saves and settings. To remove the game, run `Uninstall.bat` in its folder (your saves stay).

## Playing in VR

| | | | |
|---|---|---|---|
| Right trigger | gas | Left trigger | brake, reverse |
| Left stick | steer | Right stick | left / right: change weapon |
| A | machine guns | B | special weapon |
| Left grip | turbo | Right grip | tight turn |
| Right stick click | next view | Menu or Y | pause |

- In menus either stick moves, A or the right trigger chooses, B goes back. Where the game asks for a letter, Y is yes and X is no.
- Taking the headset off pauses the match.
- Not straight in front of you? Pause, Game Or Die Options, VR, Recenter.

On the monitor: the game's own keys, or a gamepad (RT gas, LT brake, A machine guns, B special weapon). The readme in the
download has the whole list.

## What's in it

- The whole game: all six arenas, every driver and their endings, the movies and the CD's own music, from your disc.
- Every building at its full detail, however far away it is.
- The view from the car or from behind it, in the headset and on the monitor.
- Game Or Die Options, in the game's own menus: views, comfort, menu and HUD size, graphics, controls.
- A comfort vignette, and Leftorium for left-handed play.
- Autosave after each arena you win. It never writes over a save you named.
- Photo mode: pause, fly around the arena and save a picture.
- The game's own cheats as switches: invulnerable, infinite weapons, ultra weapons.
- Gamepad with rumble, and controller rumble in VR.

Played on a Meta Quest, from a PC, through Virtual Desktop. Other PC VR headsets should work too; they have not been tried.

The other one is out too: [Twisted Metal 2 VR](https://github.com/GameOrDie007/Twisted-Metal-2-VR).

## For tools and hubs

`Setup.bat -Quiet -Json [-Detect | -Uninstall | -Collect] [-GamePath "<drive, image or folder>"] [-InstallPath <folder>]
[-NoShortcuts] [-AddToSteam | -NoSteam] [-CloseSteam]`. Exit codes: 0 done, 1 no disc found, 2 error. The installed
version is in `version.txt` in the game's folder.

## Support

Plays on the monitor and not in the headset? Start SteamVR, Virtual Desktop or Quest Link first, then the game. This is a
32-bit game, and each of them sets itself up for those the first time it runs.

Something went wrong? Run `Collect logs.bat` in the game's folder and send in the zip it makes, on
[Discord](https://discord.gg/tZdccWFpAc) or as an issue here, and say what happened.

Mods are always free. If you'd like to support more ports: https://patreon.com/GameOrDie

## License

Free to play; all rights reserved by Game Or Die (see LICENSE). Twisted Metal and its name belong to their owners.
Other people's parts keep their own licenses, which are in the download.
