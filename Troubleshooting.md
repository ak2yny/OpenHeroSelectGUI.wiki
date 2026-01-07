## MUA: I See only 25 Characters, Despite Enabling 50 in the Settings
- The stage set-up in the MUA tab shows 25 locations only (the default).
- Enabling more than 27 (50) characters in the settings doesn't change anything.
- All you need is to [select a stage](https://github.com/ak2yny/OpenHeroSelectGUI/wiki/Instructions#managing-stages-for-mua) that holds more characters.

## MUA: Stage Is Blank
- It looks like it's not possible to add characters to the roster.
- To fix it, please look at the [installation instructions](https://github.com/ak2yny/OpenHeroSelectGUI/wiki/Instructions#installation) again, and re-install the GUI again, if necessary. Installing the GUI into the same directory will repair the installation.
- Make sure to only start the GUI with the OpenHeroSelectGUI (symbolic link) in the main directory of OHS. Alternatively, create your own shortcut, as instructed in the installation instructions.
- Never start the GUI with the OpenHeroSelectGUI.exe in the OHSGUI folder, unless you know what you're doing.

## Some characters that I unlocked in the GUI are locked in the game
- MO2 users only: This is due to an unlock limit of 31 in the original game.
  - For roster hack users with a bigger roster, to enable more than 31 unlocks, the herostat mod (['Game or Mod Path'](https://github.com/ak2yny/OpenHeroSelectGUI/wiki/Instructions#settings)) must be patched. Do that with the _'MUA Patch Herostat Mod'_ tool in the [MO2 tools menu](https://youtu.be/Ax3DiVDO4U8?t=135) (the linked video shows the tools menu @2:15, but it's about a different game and tool).
- All users: Settings.dat saves unlocks and it can interfere with the unlock definitions of the current roster. To reset it, [clear the saves](https://github.com/ak2yny/OpenHeroSelectGUI/wiki/Instructions#managing-saves).
- Alternatively, you can use the [unlock all characters cheat](https://marvelmods.com/forum/index.php?msg=204227).

## Installed skin has problems
- When using the skin, attacks and powers don't work correctly and the HUD head doesn't show.
- MO2 users: To fix it, you must copy all packages (at least the ones from the character you're adding skins to) to the mod where the herostat is saved to (_"Game or Mod Path"_). [Here's a video](https://youtu.be/_WDPm2kYzNA?t=1710). [More details](https://github.com/ak2yny/OpenHeroSelectGUI/wiki/Instructions#skin-editor--installer) (step iii).
- Direct method: This should only happen if the game is in a protected or problematic location (Program Files, Windows, other System folders, sometimes Documents or Desktop). To fix it, move the game to an unprotected location, such as _"D:\Games"_ or _"C:\Modding"_. Don't forget to update the _"Game or Mod Path"_ to the new location.