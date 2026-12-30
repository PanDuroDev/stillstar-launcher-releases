# Stillstar Launcher

Downloads, updates, repairs, and starts the game [Stillstar](https://github.com/PanDuroDev/stillstar-releases) on Windows 10 and 11, in English and Arabic. The source code is not here.

![The launcher while it downloads the game](launcher.webp)

## Install

1. Download [Stillstar-Launcher-Setup.exe](https://github.com/PanDuroDev/stillstar-launcher-releases/releases/latest/download/Stillstar-Launcher-Setup.exe) and start it. It needs no administrator.
2. Open the launcher and choose Install. It downloads the game and puts it in place by itself.
3. Choose Play.

Windows may warn of an unknown publisher, because the program is not signed. More info, then Run anyway, starts it.

To check the file, compare it with the `.sha256` file beside it:

```powershell
Get-FileHash .\Stillstar-Launcher-Setup.exe
```

From version 0.2.0 on, the launcher keeps itself and the game up to date; this can be switched off in its settings. Version 0.1.0 cannot do that yet: install the newest file over it once. To remove it, use the list of apps in the Windows settings. Saved games stay.

## Settings

A download can be limited to any speed, and can go on beside the clock when the launcher is closed.

![The settings of the launcher](settings.webp)

## Licences

[THIRD_PARTY.md](THIRD_PARTY.md) names the fonts, icons, and libraries in the launcher.
