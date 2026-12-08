# AURA UI

<p align="center">
  <img src="AURA-UI-preview.png" alt="AURA UI v1.2.0 preview" width="100%">
</p>

**AURA UI - Live Wallpaper & Dock** (v1.2.1, made by T4RG)

## How to start

Double-click `WinUIGallery.exe`. The wallpaper starts immediately, and the glass dock replaces the Windows taskbar.

An **AURA UI** entry is created in the Start Menu automatically.

## Settings

- Open **Start Menu > AURA UI**
- Or click the AURA UI tray icon under the hidden-icons arrow

## Good to know

- Closing the settings window hides it to the tray; the wallpaper and dock keep running.
- To fully exit, right-click the AURA UI tray icon and select **Exit**. The normal Windows desktop and taskbar are restored automatically.
- Wallpapers, videos, music, and sound are supported.
- A first copy of an oversized video is cached in `%LOCALAPPDATA%\WinUIGallery\vcache` to save RAM.
- Startup can be enabled in **Settings > General > Run at Windows startup**.

## Uninstall

1. Close AURA UI from the settings window.
2. Delete this folder.
3. Remove the **AURA UI** Start Menu entry.
4. If startup was enabled, remove `WinUIGallery` under:
   `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`

## Requirements

Windows 10 build 19041 or newer, or Windows 11, x64. The required runtime is bundled.
