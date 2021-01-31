## This is a list of workarounds to get games running on Linux.
This list generally assumes you're using Proton as described in the [Using Proton](https://github.com/derrod/legendary/wiki/Using-Proton) page of the wiki.

Also, this is very WIP and will be edited/expanded upon with new games/game updates

***

## Elite Dangerous
Elite Dangerous requires a custom Wine Mono version (which can be downloaded from [redmcg/wine-mono](https://github.com/redmcg/wine-mono/releases/)) and one-time usage of a Windows VM/PC.

First, try launching the game once with Proton and a Prefix set. This will create necessary directorys and fail with `The entry point method could not be loaded...`

Once you have the custom Mono version, open your Terminal Emulator, set the `STEAM_COMPAT_DATA_PATH` variable to your Proton prefix (using `export` to set variables) and set `WINEPREFIX` to `$STEAM_COMPAT_DATA_PATH/pfx` (the `pfx` folder inside your Proton prefix, which is your wine prefix)

Lastly, navigate to your Proton installation (by default in `/home/$USER/.steam/steam/steamapps/common`), into the `dist` folder, `bin` folder and then start `wine64` with the arguments `msiexec /i /path/to/your/wine-mono-5.1.1.2_ED-x86.msi`. A one-liner for all of that, assuming you have Proton 5.13 stored inside your default steam folder and the latest wine-mono is in your Downloads folder, would be `/home/$USER/.steam/steam/steamapps/common/Proton 5.13/dist/bin/wine64 msiexec /i /home/$USER/Downloads/wine-mono-5.1.1.2_ED-x86.msi`

This is how far you're able to get inside Linux. Now, you'll have to switch to your Windows PC/VM and link your Epic Games Account with your Frontier account, as trying to do that on Linux crashes the launcher. Once your account is linked, pressing "Play" on the launcher works just fine and the game runs (and quite well might I add)

## Star Wars: Battlefront II

See https://github.com/derrod/legendary/wiki/Star-Wars:-Battlefront-II

## HITMAN 3

See https://github.com/derrod/legendary/wiki/Hitman-3-Guide
