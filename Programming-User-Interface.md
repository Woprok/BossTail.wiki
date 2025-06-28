# UI and UI Data

The game uses a screen-based UI system managed by a single [UIManager script](https://github.com/Woprok/BossTail/blob/master/user_interface/UIManager.gd) object. The `UIManager` controls which screen is currently active and handles transitions between them. All screens are placed on the `CanvasLayer` in the [UIManager scene](https://github.com/Woprok/BossTail/blob/master/user_interface/UIManager.tscn).

All UI screens inherit from a shared abstract base class [ScreenBase](https://github.com/Woprok/BossTail/blob/master/user_interface/ScreenBase.gd).

UI data is decoupled from the gameplay logic and presented primarily through the external resources (e.g., [UserSettings](https://github.com/Woprok/BossTail/blob/master/data_resources/UserSettings.gd)) and signals (e.g., [GameEvents](https://github.com/Woprok/BossTail/blob/master/GameEvents.gd)). 

[Game Instance](https://github.com/Woprok/BossTail/blob/master/GameInstance.gd) functionality includes: 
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
`keybindable action` for settings are defined here.
- `LocalUserSettings` represents the actual data structure holding customizable options and includes `ResetValues` to restore defaults.
* [PlayerDataModel](https://github.com/Woprok/BossTail/blob/master/data_resources/PlayerDataModel.gd) and [BossDataModel](https://github.com/Woprok/BossTail/blob/master/data_resources/BossDataModel.gd) DataModel  
Main data sources for the HUD. Signals from these models drive updates to the health bars, action indicators, and other HUD components.

### Notes
Most data is defined as `.tres resources`. Script changes may not take effect unless the resource is explicitly modified or reloaded.

### Controls:
#### [ActionButton](https://github.com/Woprok/BossTail/tree/master/user_interface/controls/ActionButton)  
Control for Action Bar Actions. Mainly visuals and how they change, when used.  
Currently does not implement any button functionality.  
#### [AmmoIndicator](https://github.com/Woprok/BossTail/tree/master/user_interface/controls/Ammo)  
Ammo Indicator is control placed on top of the Action Button to display current ammo status. Ammo Circles can draw either circles or fly.  
[Ammo Status](https://github.com/Woprok/BossTail/blob/master/data_resources/AmmoStatus.gd) describes data that are used in Ammo Indicator.
#### [HealthBar](https://github.com/Woprok/BossTail/tree/master/user_interface/controls/HealthBars)  
Controls for showing both Boss and Player health. Basically, wrapper around the progress bar with additional features such as tween and label.     
[Health Status](https://github.com/Woprok/BossTail/blob/master/data_resources/HealthStatus.gd) describes data that are used in Health Bars.
#### [Settings](https://github.com/Woprok/BossTail/tree/master/user_interface/controls/Settings)  
Contains KeybindList and KeybindSettingControl that are used for creating, changing and outputting list of keybindings that can be applied to the game.  
This list is transformed into array of [KeybindSetting](https://github.com/Woprok/BossTail/blob/master/data_resources/KeybindSetting.gd) for each keybind.  

This is most complicated code chain in the UI to follow as it interacts with Controls, Input Prompts and Tutorial.

#### [Tutorials](https://github.com/Woprok/BossTail/tree/master/user_interface/controls/Tutorials)  
TutorialHint is control that displays data from [TutorialDataModel](https://github.com/Woprok/BossTail/blob/master/data_resources/TutorialDataModel.gd)

### List of Screens:
* MenuScreen   
Simple Menu screen that serves as default screen.
* SettingsScreen   
Handles reset and save of various customize-able settings. Included options are: Fullscreen Toggle, Audio Volume, Mouse Sensitivity, Keybinds.  
This screen uses data from UserDataSettings and LocalUserSettings. In general, LocalUserSettings is storing values and UserDataSettings contains methods and functionality for applying or changing settings across the game.  
* LevelScreen   
Simple UI for selecting level to play. Supports some basic debug functionality to enable/show additional development levels.
* CreditsScreen  
Simple Credits screen with no special functionality.
* GameScreenBase - HUDScreen, NoneScreen   
Screens that are use-able only during the game.  
HUDScreen is collection of various widgets/controls: HealthBars, TutorialHints, Actions, TutorialHints
[HUDScreen script](https://github.com/Woprok/BossTail/blob/master/user_interface/screens/HUDScreen.gd) is responsible for updating all widgets/controls to show correct value during the game.

* PausaScreenBase - PauseScreen, VictoryScreen, DefeatScreen   
Screens that are use-able, when game is paused.