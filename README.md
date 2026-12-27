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

A new version of the launcher is installed over the old one with the same file. To remove it, use the list of apps in the Windows settings. Saved games stay.

## Licences

[THIRD_PARTY.md](THIRD_PARTY.md) names the fonts, icons, and libraries in the launcher.
