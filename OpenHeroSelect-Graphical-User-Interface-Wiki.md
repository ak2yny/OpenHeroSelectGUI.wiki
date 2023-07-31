A [Graphical User Interface](https://en.wikipedia.org/wiki/Graphical_user_interface) (GUI for short) to control the features of [OpenHeroSelect](https://github.com/TheRealPSV/OpenHeroSelect) (OHS for short).

## Table of Contents:
* [Installation](#installation)
* [Create a Roster](#create-a-roster)
* [Build a Roster/Herostat](#build-a-roster-herostat)
* [Options](#options)
* [Backups](#backups)
<br/><br/>

## Installation
- The goal is to have a single [exe](https://en.wikipedia.org/wiki/.exe) (optionally with a few folders and DLLs) which are added to the OHS folder. Unfortunately, building a [Windows App SDK project (unpackaged)](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/deploy-unpackaged-apps) does not seem to support that. As a result, we have 170+ files and folders next to the main .exe, which make finding the correct .exe difficult for normal users. Because OHS as well as my idea for the GUI are based on a portable [extract and run](https://www.quora.com/Whats-the-difference-between-installing-something-and-just-extracting-and-running-something) basis, a packaged version with automatic installation is not an option (yet). OHS and the GUI are configured in such a way that there are no files left in the system, except the ones that the user manually sets.
- To install, [extract](https://youtu.be/8D4OgOeE1Kc?t=99) the OHSGUI[version].[7z](https://en.wikipedia.org/wiki/7z) archive and copy the extracted files to the OHS folder or copy the .7z and extract it in the OHS folder or [extract it directly to the OHS folder](https://youtu.be/Gm1-EDnVydY?t=120). The GUI can also be used without OHS, but in order to be able to run OHS, it must be in the OHS folder. The [latest version](https://github.com/TheRealPSV/OpenHeroSelect/releases/latest) is required. Existing settings are recognized.
![OHS](https://github.com/ak2yny/OpenHeroSelectGUI/assets/92672223/16b76474-ed2b-4b9a-acde-5adcf8e2f9ef)
- In this OHS folder, find OpenHeroSelectGUI.exe (the one with the [white S.H.I.E.L.D. icon](https://github.com/ak2yny/OpenHeroSelectGUI/blob/master/cs_source/Assets/SHIELD_Logo_GUI.png)) and run it.
- For easier access, [make a shortcut](https://youtu.be/wYHn-Uf9HWQ?t=177) of OpenHeroSelectGUI.exe in the location of your choice (e.g. [Desktop](https://youtu.be/vh_sQAhG0Lk?t=67)). For non-Desktop shortcuts, shift + right-click on the .exe and select `Create shortcut`. The shortcut can then be moved anywhere (taskbar, start-menu, etc.). The .exe can also simply be dragged & dropped to these locations (a link symbol will confirm that a link will be created - if the link symbol doesn't appear, hold shift + ctrl while dragging the file).

## Create a Roster
- Navigate to the MUA or XML2 tab.
- Add new characters by dropping their herostat on the available list on the left or by using the browse button `...`.
  - Alternatively, you can also add herostats to the game's xml folder like you do with OHS (`mua/xml` for MUA).
  - If you merged the GUI with the existing OHS you will already have all your previously added characters available.
- Build your roster by double-clicking on available characters on the left, or by dragging & dropping on either a location or the selected characters list on the right.
  - For MUA, you can also click on a character and then on a location.
  - Replace characters by dragging new characters onto an occupied location (MUA), or by removing one from the list (select and delete) and adding the new one.
- Manually save the roster for later or [run OHS](#build-a-roster-herostat). Ways to save the roster:
  - Automatically, when OHS runs or the GUI is closed normally.
  - Press `S` on the keyboard.
  - Click on the `Save` button.
  - Click on the `Save as...` button or press `Ctrl` + `S` to save the roster with a custom name. (Note: This roster must be saved and restored through an .ini file, the location doesn't matter).

## Build a Roster/Herostat
- If you start the GUI for the first time and if the OHS settings are missing, you have to define the game's folder in the [settings tab](#options).
- Click on `Run OHS` (or press Ctrl + R) to let OHS do its magic.
- If there was an error, the GUI will open explorer and select the error.log.
  - If you don't know how to handle the error yourself, upload the .log to [MarvelMods on Discord](https://discord.com/channels/449510825385000960/449515176312569856).

## Options
- If you start the GUI for the first time, you have to define the game's folder in the settings tab (gear icon on the bottom left).
  - If all fields are empty, use the browse button `...` next to the 'Game Installation Path' field.
    - Browse for the start-up .exe that is in the game's installation folder (by default it's Xmen.exe for XML2 and Game.exe for MUA).
    - The default installation folder is `C:\Program Files (x86)\Activision\Marvel - Ultimate Alliance`.
    - This will automatically fill the 'Game or Mod Path' field and set the correct .exe file for OHS.
  - Otherwise, use the browse button `...` next to the 'Game or Mod Path' field.
    - The folder is the same as above, but you don't select the .exe, but the installation folder directly.
    - [MO2](https://www.modorganizer.org/) users will need to use this field and select an MO2 mod folder. Make sure that the selected folder has a data folder in it.
    - This field is filled automatically, if you merged the GUI with an existing OHS.
- MO2 users can optionally, use the browse button `...` next to the 'Game Installation Path' field, to select the .exe in a different location.
  - This can be the MO2 .exe.
  - Optionally, paste an argument into the 'Arguments for MO2' field. For example, `"moshortcut://Marvel Ultimate Alliance:Marvel Ultimate Alliance Online Enabled"` will automatically start the instance with the name `Marvel Ultimate Alliance` through the executable with the name `Marvel Ultimate Alliance Online Enabled`. ![MO2exe](https://github.com/ak2yny/OpenHeroSelectGUI/assets/92672223/fafcbf71-c182-4a48-9531-54de202b4717)
- Saved OHS settings will load automatically, if you merged the GUI with an existing OHS.
  - The rest of the settings are usually not important, but I recommend to leave most settings default or disabled.
  - You can enable to automatically start the game for example. This will apply when [OHS runs](#build-a-roster-herostat), but not for MO2 users.
- In each game tab, there are game specific options available.
  - Enable the unlock feature with a switch to update unlocks according to the unlock selection in the selected list. (Previous unlocks are retained if this option is disabled.)
  - For XML2 you can choose the roster size, for MUA you can select the stage layout and model.
  - For MUA you can enable or disable to update the stage, this will also affect the chosen effects.
  - For MUA you can also select how to handle the effects. If you care about the background in the `F12` menu, you may want to enable this option. This will only enable the first two effects, because hidable effects are limited.
  - Load default characters or a random roster by clicking on the arrow next to the `Load ...` button underneath the selected list.
  - Here you can also find a button to run the game through the UI (user interface). This button works regardless whether you are an MO2 user or not, as long as the settings are correct.

## Backups
- The GUI will automatically save the selected characters and will continue with the same roster when launched next time.
- To backup rosters externally, just copy the complete mua or xml2 folder.
  - If you manually save rosters with custom names, you may want to save them in the mua or xml2 folder, so that they are included in a backup. The roster files (.cfg) are always saved in the mua/xml2 (rosters) folder, even if the save location was chosen elsewhere.
- To restore a saved roster manually:
  - Use the `Load Settings` button an browse for an .ini file that was saved with OHS.
  - Alternatively, load roster .cfg files directly through the `Load ...` button underneath the selected list.
