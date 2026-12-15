# Installing Scrolls of Doom

## What you need

- Windows 10 or 11, 64-bit
- A graphics card and driver that support Direct3D 12 or Vulkan
- About 300 MB of free disk space, plus room for the download
- A keyboard and mouse

So far the game has been tested only on Windows 11 with an AMD Radeon RX 9070 XT. Minimum requirements are not known yet, so reports from other hardware are very welcome.

## Install

1. Open the [Releases page](../../releases) and pick the newest release.
2. Under **Assets**, download `ScrollsOfDoom-<version>-windows.zip`. You do not need the "Source code" files.
3. Right-click the zip, choose **Extract All**, and pick a folder you can write to, such as one in Documents.
4. Open that folder and double-click `ScrollsOfDoom.exe`.

There is no installer, and nothing else to install.

## The Windows warning

The game is not code-signed, so Windows may show **"Windows protected your PC"** the first time. If you downloaded the zip from this repository's Releases page, choose **More info**, then **Run anyway**.

## Updating

Download the newer zip and extract it over the old folder, or into a new one. Saves are kept separately, though a save from an older test build may not work.

## Where your files are

Paste this into the File Explorer address bar:

```
%APPDATA%\Godot\app_userdata\Scrolls of doom godot
```

Saved games are in there. The log file for bug reports is `logs\godot.log`.

## Uninstall

Delete the folder you extracted. To remove your saves too, delete the folder above.

## Trouble

| Problem | Try |
|---|---|
| The game does not start, or the window is black | Update your graphics driver |
| The mouse does not turn the camera | Click in the game window |
| It runs slowly | Press F3 for the frame rate, and include it in your report |

Still stuck? [Open an issue](../../issues).
