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
Used notably in [TutorialHint](https://github.com/Woprok/BossTail/blob/master/user_interface/controls/Tutorials/TutorialHint.gd) to dynamically replace key names in tutorial messages based on actual keybindings.

Used in [TutorialHint](https://github.com/Woprok/BossTail/blob/master/user_interface/controls/Tutorials/TutorialHint.gd) to replace `key codes` in tutorial messages based on actual `keybindings`.

(https://github.com/Woprok/BossTail/blob/master/user_interface/controls/Tutorials/TutorialHint.gd) to set text by converting Prompt to Key to Symbol. Thus replacing tutorial actions as defined in [TutorialDataModel](https://github.com/Woprok/BossTail/blob/master/data_resources/TutorialDataModel.gd) with Symbols.
* [TutorialDataModel](https://github.com/Woprok/BossTail/blob/master/data_resources/TutorialDataModel.gd)
Game shows tutorial only in single level, so this contains all texts showed in the tutorial. This is written as general class, thus any boss level is actually able to show different Tutorial, if desired.
* [UserSettings](https://github.com/Woprok/BossTail/blob/master/data_resources/UserSettings.gd) and [LocalUserSettings](https://github.com/Woprok/BossTail/blob/master/data_resources/LocalUserSettings.gd)  
Represent persistent configuration / preferences as edited by user.  
UserSettings is handling saving, loading and applying the changes on start up and on saving changes in settings screen.  
Most importantly it defines keys that can be rebinded.  
LocalUserSettings is resource structure that represents user changes to default settings. Importantly it contains ResetValues that sets all values to default.    
* [PlayerDataModel](https://github.com/Woprok/BossTail/blob/master/data_resources/PlayerDataModel.gd) and [BossDataModel](https://github.com/Woprok/BossTail/blob/master/data_resources/BossDataModel.gd) DataModel  
This is main bridge between UI and Gameplay. HUD uses these resources and their signals to update values in HUD controls.

### Notes
Most of these are defined as resources. Thus to apply changes you need to edit resource as script changes might not apply.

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