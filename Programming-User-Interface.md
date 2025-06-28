# UI and UI Data

The game uses a screen-based UI system managed by a single [UIManager script](https://github.com/Woprok/BossTail/blob/master/user_interface/UIManager.gd) object. The `UIManager` controls which screen is currently active and handles transitions between them. All screens are placed on the `CanvasLayer` in the [UIManager scene](https://github.com/Woprok/BossTail/blob/master/user_interface/UIManager.tscn).

All UI screens inherit from a shared abstract base class [ScreenBase](https://github.com/Woprok/BossTail/blob/master/user_interface/ScreenBase.gd).

UI data is decoupled from the gameplay logic and presented primarily through the external resources (e.g., [UserSettings](https://github.com/Woprok/BossTail/blob/master/data_resources/UserSettings.gd)) and signals (e.g., [GameEvents](https://github.com/Woprok/BossTail/blob/master/GameEvents.gd)). 

[Game Instance](https://github.com/Woprok/BossTail/blob/master/GameInstance.gd) contains following UI related functionality: 
 - switching UI 
 - pausing / unpausing the game 
 - preloading, transitions, restarting and switching levels
 - start up
 - quit

## Core Classes:
* [UIManager script](https://github.com/Woprok/BossTail/blob/master/user_interface/UIManager.gd) and [UIManager scene](https://github.com/Woprok/BossTail/blob/master/user_interface/UIManager.tscn)   
Manages active UI screens and handles transitions between them.
* [ScreenBase script](https://github.com/Woprok/BossTail/blob/master/user_interface/ScreenBase.gd)   
Abstract base class for all UI screens. Individual screens extend this class to implement their own logic.
* [GameScreenBase script](https://github.com/Woprok/BossTail/blob/master/user_interface/GameScreenBase.gd)   
Shared base class for in-game screens. Handles hiding the mouse cursor during gameplay.
* [PausableScreenBase script](https://github.com/Woprok/BossTail/blob/master/user_interface/PauseableScreenBase.gd)   
Shared base class for screens shown when the game is paused. Handles displaying the mouse cursor in paused state.
* [UI Types](https://github.com/Woprok/BossTail/blob/master/user_interface/UITypes.gd)
Defines screen types using the `enum Mode`, which is used by `UIManager` to switch between screens.

## Core Assets and Data:
* [UIMenuTheme resource](https://github.com/Woprok/BossTail/blob/master/user_interface/assets/UIMainTheme.tres)
Defines the primary theme for UI screens. Custom controls typically use additional dedicated theme resources.
* [Input Prompts](https://github.com/Woprok/BossTail/tree/master/user_interface/input_prompts)  
Input prompts use a font to render glyphs inside a `RichTextLabel`. Scripts convert Godot's `enum Key` into symbols that represent glyph in the font. 
Used in [TutorialHint](https://github.com/Woprok/BossTail/blob/master/user_interface/controls/Tutorials/TutorialHint.gd) to replace `tutorial key codes` in tutorial messages based on actual `keybindings`.
* [TutorialDataModel](https://github.com/Woprok/BossTail/blob/master/data_resources/TutorialDataModel.gd)  
Contains all text and tips displayed in the tutorial. Although only used in tutorial level currently, the system supports per-level tutorials via the `boss data model` that holds reference to `TutorialDataModel scene`.
* [UserSettings](https://github.com/Woprok/BossTail/blob/master/data_resources/UserSettings.gd) and [LocalUserSettings](https://github.com/Woprok/BossTail/blob/master/data_resources/LocalUserSettings.gd)  
Manage persistent user configuration and preferences.  
- `UserSettings` handles saving, loading, and applying settings on game launch and in the settings.  
Keybinds in the settings use `customizable_keybinds` to allow customizing keys for the actions.  
- `LocalUserSettings` represents the actual data structure holding customizable options and includes `ResetValues` to restore defaults.
* [PlayerDataModel](https://github.com/Woprok/BossTail/blob/master/data_resources/PlayerDataModel.gd) and [BossDataModel](https://github.com/Woprok/BossTail/blob/master/data_resources/BossDataModel.gd) DataModel  
Main data sources for the HUD. Signals from these models drive updates to the health bars, action indicators, and other HUD components.

### Notes
Most data is defined as `.tres resources`. Script changes may not take effect unless the resource is explicitly modified or reloaded.

## Controls and Screens
Basic overview of all controls and screens.  

### Controls:
#### [ActionButton](https://github.com/Woprok/BossTail/tree/master/user_interface/controls/ActionButton)  
Visual representation of actions in the Action Bar. Handles visual state ready/cooldown. Current version is not a button as the control scheme does not allow mouse in the HUD.
#### [AmmoIndicator](https://github.com/Woprok/BossTail/tree/master/user_interface/controls/Ammo)  
Ammo Indicator is control placed over an Action Button to represent ammo status.
- Ammo Circles are used to draw either circles or fly.
- [Ammo Status](https://github.com/Woprok/BossTail/blob/master/data_resources/AmmoStatus.gd) describes data that are used in Ammo Indicator.
#### [HealthBar](https://github.com/Woprok/BossTail/tree/master/user_interface/controls/HealthBars)  
Controls for displaying both Boss and Player health. Wrapper around the progress bar with additional features such as damage tweening and label.     
- [Health Status](https://github.com/Woprok/BossTail/blob/master/data_resources/HealthStatus.gd) describes data that are used in Health Bars.
#### [Settings](https://github.com/Woprok/BossTail/tree/master/user_interface/controls/Settings)  
Includes controls for listing and modifying keybindings: 
- KeybindList
- KeybindSettingControl   
Keybinding data is saved as an array of [KeybindSetting](https://github.com/Woprok/BossTail/blob/master/data_resources/KeybindSetting.gd)  

#### [Tutorials](https://github.com/Woprok/BossTail/tree/master/user_interface/controls/Tutorials)  
Contains TutorialHint, the control that renders tutorial messages based on [TutorialDataModel](https://github.com/Woprok/BossTail/blob/master/data_resources/TutorialDataModel.gd).  
- Utilizes input prompts to format the text.

### List of Screens:
#### [MenuScreen](https://github.com/Woprok/BossTail/blob/master/user_interface/screens/MenuScreen.gd)   
Default entry screen with standard options (Play, Settings, Credits, Quit).
#### [SettingsScreen](https://github.com/Woprok/BossTail/blob/master/user_interface/screens/SettingsScreen.gd)   
Allows players to configure: 
- Fullscreen Toggle
- Audio Volume
- Mouse Sensitivity
- Keybindings  
Uses `UserSettings` to apply changes and `LocalUserSettings` to store them.
#### [LevelScreen](https://github.com/Woprok/BossTail/blob/master/user_interface/screens/LevelScreen.gd)   
Displays available levels to play. Includes debug-only levels if debug mode is active.
#### [CreditsScreen](https://github.com/Woprok/BossTail/blob/master/user_interface/screens/CreditsScreen.tscn)   
Displays credits. Simple screen with no additional logic.  
#### In-Game Screens
Screens derived from `GameScreenBase` → `HUDScreen`, `NoneScreen`  
In other words, screens that are active during the gameplay. 
- [NoneScreen](https://github.com/Woprok/BossTail/blob/master/user_interface/screens/NoneScreen.tscn) shows no UI elements, used for cinematics
- [HUDScreen](https://github.com/Woprok/BossTail/blob/master/user_interface/screens/HUDScreen.gd) shows and updates: HealthBars, Actions and TutorialHints
#### Pauseable In-Game Screens
Screens derived from `PausableScreenBase` → `PauseScreen`, `VictoryScreen`, `DefeatScreen`   
Game is paused, when these screens are showed.  
- [PauseScreen](https://github.com/Woprok/BossTail/blob/master/user_interface/screens/PauseScreen.gd)
- [VictoryScreen](https://github.com/Woprok/BossTail/blob/master/user_interface/screens/VictoryScreen.gd)
- [DefeatScreen](https://github.com/Woprok/BossTail/blob/master/user_interface/screens/DefeatScreen.gd)