## Installation
- [Download](https://github.com/ak2yny/OpenHeroSelectGUI/releases/latest) the [GUI](https://github.com/ak2yny/OpenHeroSelectGUI/wiki).
- To install, [run self extracting archive](https://youtu.be/JJwv1tZPaWY?t=120) OHSGUI-[version].exe and enter/paste or browse for the path to the [OHS](https://github.com/ak2yny/OpenHeroSelectGUI/wiki) folder.
  - First [Install OHS](https://youtu.be/WCxbEQo3Zhg?t=138) if it isn't already. The OHS folder should look like 
[this](https://github.com/ak2yny/OpenHeroSelectGUI/assets/92672223/eacb0ee9-09dd-486e-ab76-5492d4080e29) (only OpenHeroSelect.exe and json2xmlb.exe are required, everything else is optional, incl. help_files folder, error.log, LICENCE.txt and Source Code.txt).
  - OHS and the GUI are portable, which means that they can be moved (in their _entirety_) to a different location at any time. However, **_portable programs cannot be used from locations that are synchronized with OneDrive_**.
  - Advanced users can alternatively use [7-zip](https://en.wikipedia.org/wiki/7z) to open OHSGUI-[version].exe, extract it and copy the extracted files to the OHS folder or copy the .exe and extract it in the OHS folder or [extract it directly](https://youtu.be/Gm1-EDnVydY?t=120) [to the OHS folder](https://github.com/ak2yny/OpenHeroSelectGUI/assets/92672223/16b76474-ed2b-4b9a-acde-5adcf8e2f9ef). The GUI can also be used without OHS, but in order to be able to run OHS, it must be in the OHS folder.
  - The [latest version](https://github.com/TheRealPSV/OpenHeroSelect/releases/latest) is required. Existing settings are recognized.
- In this OHS folder, find OpenHeroSelectGUI with the [white S.H.I.E.L.D. icon](https://github.com/ak2yny/OpenHeroSelectGUI/blob/master/cs_source/Assets/SHIELD_Logo_GUI.png) and run it.
- Optionally, [make a shortcut](https://youtu.be/wYHn-Uf9HWQ?t=177) of OpenHeroSelectGUI.exe in the location of your choice (e.g. [Desktop](https://youtu.be/vh_sQAhG0Lk?t=67)).
  - For non-Desktop shortcuts, shift + right-click on the .exe and select `Create shortcut`. The shortcut can then be moved anywhere (taskbar, start-menu, etc.).
  - The .exe can also simply be dragged & dropped to these locations (a link symbol will confirm that a link will be created - if the link symbol doesn't appear, hold shift + ctrl while dragging the file).
  - Important: Make sure to use OpenHeroSelectGUI.exe for shortcuts. The self extracting archive automatically creates a link in the OHS' main folder, but it can't be used for shortcuts.
  - Equally important: By default, the GUI is in the OHSGUI subfolder, but requires access to the main OHS folder. To apply this to the shortcut, define the start in field to point to the OHS' main folder:

    ![OpenHeroSelectGUI - Shortcut Properties 2023-08-01 4_38_19 PM](https://github.com/ak2yny/OpenHeroSelectGUI/assets/92672223/a6b75c78-146b-4aa0-8e92-9ec86f77204d)

- Optionally, [add additional stage models](https://github.com/ak2yny/OpenHeroSelectGUI/blob/master/stages/.models/How%20to%20install.txt) for MUA:
  - [Nuhverah's stages](https://marvelmods.com/forum/index.php/topic,11177) come ready for the GUI (just copy to the stages folder as instructed in the instructions text file) - [link 2023](https://www.mediafire.com/file/vtmd3961otytkwx/50R+Custom+Stages+by+nuhverah.rar/file)
  - [Outsider's](https://marvelmods.com/forum/index.php/topic,11035) and [Emanuel(MUAXP)'s](https://marvelmods.com/forum/index.php/topic,11317) stage details are included, but not the models, to save space. Extract the stage models in folders to the `[OHSGUI]/stages/.models` folder and use [TeamStageCollection2OHSGUI.bat](https://github.com/ak2yny/OpenHeroSelectGUI/blob/master/stages/.models/TeamStageCollection2OHSGUI.bat) or [SuperTeamStageMarvelMods2OHSGUI.bat](https://github.com/ak2yny/OpenHeroSelectGUI/blob/master/stages/.models/SuperTeamStageMarvelMods2OHSGUI.bat) respectively to automatically sort the files for the GUI.


***


## The UI (User Interface)
- The main part of this app is the roster creation UI for each game, X - Men Legends II (XML2) and Marvel Ultimate Alliance (MUA). Each has its own page which you can select on the leftmost side, the so called navigation pane. I'm calling these tabs.
- The MUA tab differs from the XML2 tab. MUA has a stage selection with a menulocation layout, where we assign characters to, so they appear correctly in the stage background. XML2 has a simple list with a limit.

<img src="https://github.com/ak2yny/OpenHeroSelectGUI/assets/92672223/4575eb47-4a3e-4a77-8977-6a657e8912ba" alt="OHSGUI-SCAC-XML2" width="600"> <img src="https://github.com/ak2yny/OpenHeroSelectGUI/assets/92672223/d1839976-78d6-401e-9139-ec669024e5ef" alt="OpenHeroSelect GUI 2023-08-08 8_29_10 PM" width="600">
- In each game tab there are three main sections:
  - 1: The **_available characters_** list. This is a list of all files that are in the game's herostat folder. For MUA, that's 'mua/xml' by default. The folder (xml) can be changed in the settings tab. This can also be an absolute path (e.g. 'D:\Games\MUA\Mods\Herostats').
  - 2: The **_selected characters_** list. Characters that the user selects are added here. Each game has check-boxes to select which characters should be unlocked from the start. Custom characters are not unlockable otherwise, unless a mod does that (e.g. Improved Unlockables Mod). In MUA, there is a drop-down box, where you can select a stage effect for each character. Be warned: Only two effects can be hidden in the `F12` character menu. There's a switch in MUA that enables more than two effects, but that shows all effects, except those on locations `03` and `24`.
  - 3: The **_game specific settings_**. Here are switches to enable unlocks, select the limit or layout, and buttons to unlock all characters or starting the game.
- The remaining space in the MUA tab is taken by the layout and stage model preview, including clickable locations.
- In the XML2 tab, this space is used for an additional part to edit skins, which can be hidden.


***


## Add characters
- Install character mods to the game files or in Mod Organizer 2.
- In the character mod's archive, find the herostat.txt. The name can vary. The file is usually in the archive's main folder or data folder. Check the mod archive's readme, if you can't find it.
- Add the herostat.txt to OHS:
  - Place it in the herostatFolder (by default `mua/xml` for MUA). Rename the herostat. All files in this folder and its sub-folders will be available in the program.
  - Use the reload button to update the available characters when OpenHeroSelect GUI is running.
  - Alternatively, drag & drop a herostat on the available characters list on the left (tree view) or use the browse button `...` above the list.
  - In file explorer, you can place herostats in sub-folders. 
 Examples:
    - Creating `xml/Ant-Man.txt` will make `Ant-Man` available without tree-structure.
    - Creating `xml/MCU/Ant-Man.txt` will make `Ant-Man` available with a tree-structure, in the `MCU` sub-menu.
  - If you merged the GUI with the existing OHS you will already have all your previously added characters available.


***


## Create a Roster
- Navigate to the MUA or XML2 tab.
- Build your roster by double-clicking on available characters on the left, or by dragging & dropping on either a location or the selected characters list on the right.
  - In the MUA tab, you can also click on a character and then on a location.
  - Replace characters by dragging new characters onto an occupied location (MUA), or by removing one from the list (select and delete) and adding the new one.
- Manually save the roster for later or [run OHS](#build-a-rosterherostat). Ways to save the roster:
  - Automatically, when OHS runs or the GUI is closed normally.
  - Press `S` on the keyboard.
  - Click on the `Save` button.
  - Click on the `Save as...` button or press `Ctrl` + `S` to save the roster with a custom name. (Note: This roster must be saved and restored through an .ini file, the location doesn't matter).


***


## Build a Roster/Herostat
- If you start the GUI for the first time and if the OHS settings are missing, you have to define the game's folder in the [settings tab](#options).
- Click on `Run OHS` (or press Ctrl + R) to let OHS do its magic.
- If there was an error, the GUI will open explorer and select the error.log.
  - If you don't know how to handle the error yourself, upload the .log to [MarvelMods on Discord](https://discord.com/channels/449510825385000960/449515176312569856).


***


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
  - You can enable to automatically start the game for example. This will apply when [OHS runs](#build-a-rosterherostat), but not for MO2 users.
- In each game tab, there are game specific options available.
  - Enable the unlock feature with a switch to update unlocks according to the unlock selection in the selected list. (Previous unlocks are retained if this option is disabled.)
  - For XML2 you can choose the roster size, for MUA you can select the stage layout and model.
  - For MUA you can enable or disable to update the stage, this will also affect the chosen effects.
  - For MUA you can also select how to handle the effects. If you care about the background in the `F12` menu, you may want to enable this option. This will only enable the first two effects, because hidable effects are limited.
  - Load default characters or a random roster by clicking on the arrow next to the `Load ...` button underneath the selected list.
  - Here you can also find a button to run the game through the UI (user interface). This button works regardless whether you are an MO2 user or not, as long as the settings are correct.


***


## Backups
- The GUI will automatically save the selected characters and will continue with the same roster when launched next time.
- To backup rosters externally, just copy the complete mua or xml2 folder.
  - If you manually save rosters with custom names, you may want to save them in the mua or xml2 folder, so that they are included in a backup. The roster files (.cfg) are always saved in the mua/rosters or xml2/rosters folder, even if the save location was chosen elsewhere.
- To restore a saved roster manually:
  - Use the `Load Settings` button an browse for an .ini file that was saved with OHS or the GUI.
  - Alternatively, load roster .cfg files directly through the `Load ...` button underneath the selected list.
  - To restore a backup from the xml2 or mua folder, copy the folder back to the OHS folder. Replace existing files.
