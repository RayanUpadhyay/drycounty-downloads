# Dry County

A first-person horror survival game for Windows and macOS. Free.

**18+.** Violence, gore, strong language and flashing lights.

**[Get it from the game's site](https://drycounty.vercel.app)**, or from this repo's [latest release](../../releases/latest): `DryCounty-Setup.exe` for Windows, `DryCounty.dmg` for Mac. Each is about 1.4 GB.

This repo is only for downloads. The game's source code isn't here. "Source code" files that GitHub adds to a release hold this page and the licence, not the game.

## Installing

### Windows 10 and 11, 64-bit
1. Download `DryCounty-Setup.exe`.
2. Your browser may say it isn't commonly downloaded. In Edge: point at the download, press **...**, then **Keep**, then **Show more** and **Keep anyway**. In Chrome: open the downloads list and choose to keep it.
3. Open it. If a blue box says **Windows protected your PC**, press **More info**, then **Run anyway**.
4. Follow the installer. It installs for you only and never asks for an administrator.

**If Windows blocks it and there's no Run anyway,** that's Smart App Control, which some Windows 11 computers have on. It has no way to let one game through. We don't suggest turning it off for a game: play on another computer instead.

To remove it: Settings > Apps > Installed apps > Dry County > Uninstall. Your saved games stay in `%APPDATA%\DryCounty` until you delete that folder.

### macOS 13 or later on Apple silicon, 11 or later on Intel
1. Download `DryCounty.dmg` and open it. Drag **Dry County** into **Applications**.
2. Open Dry County from Applications. Your Mac says it couldn't check it. Press **Done**, not Move to Trash.
3. Open **System Settings > Privacy & Security** and scroll down to **Security**. Next to the line about Dry County, press **Open Anyway**. The button is there for about an hour after step 2.
4. Press **Open Anyway** again and type your Mac's password. It opens normally from then on.

On macOS 14 or earlier, this is enough: hold Control, click the game, choose **Open**, then **Open** again.

To remove it: drag Dry County from Applications to the Bin. Your saved games stay in `~/Library/Application Support/DryCounty` until you delete that folder.

### Is it the real one?
`SHA256SUMS.txt` is beside the downloads. These print a long number that should match it:

    Windows, in PowerShell:   Get-FileHash DryCounty-Setup.exe
    Mac, in Terminal:         shasum -a 256 DryCounty.dmg

## Licence and credits

Created by Rayan Upadhyay. All rights reserved. Playing it is free: see the [player licence](EULA.md). Please link to the site rather than uploading the game somewhere else.

The voices are AI. Nobody acted them, and no real person's voice was copied. Everyone whose work is in the game is [credited on the site](https://drycounty.vercel.app/credits.html).
