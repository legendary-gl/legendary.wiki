The Borderlands try to run a launcher by default that won't work out of the box, additionally the games run in DX9 by default, which exhibits a number of graphical glitches when using Wine's default DX9 to OpenGL layer in CrossOver. Unfortunately there is no option to run the Game in DX10/11.

To skip the launcher add a config section to add the `-NoLauncher` argument when running the game like so (replace the app name with the one for the specific title, e.g. "Dodo" for Borderlands 2, "Turkey" for the Pre-Sequel):
```ini
[Dodo]
start_params = -NoLauncher
```
