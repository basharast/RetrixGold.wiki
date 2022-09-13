You can start RetriXGold from any launcher you want as in RetroPass:


## Example

`rgx:?cmd=retrixgold -L cores\\snes9x_libretro.dll "Batman Returns.sfc" &launchOnExit=retropass:`


**Full path is not required** RetriXGold will search for the game within the selected folder

if there is a match it will start the game directly, once the game stopped it will callback the `launchOnExit` parameter

when the game not found RetriXGold will ask the user if he want to go back to the launcher.