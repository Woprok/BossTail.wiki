# UI and UI Data

The game uses a screen-based UI system managed by a single `UIManager` object. The `UIManager` controls which screen is active and handles transitions between screens. Screens are placed on the `CanvasLayer` of `UIManager` scene.
All screens derive from a common base class `ScreenBase`.

UI Data are presented by various resources such as [UserSettings](https://github.com/Woprok/BossTail/blob/master/data_resources/UserSettings.gd). In general UI does not access data from the game directly, but indirectly using resources and signals. Thus it's trying to be separated from the game logic as much as possible.

## Core Classes:
* [UIManager script](https://github.com/Woprok/BossTail/blob/master/user_interface/UIManager.gd) and [UIManager scene](https://github.com/Woprok/BossTail/blob/master/user_interface/UIManager.tscn)   
Manages which UI screen is currently shown and handles switching between screens.
* [ScreenBase script](https://github.com/Woprok/BossTail/blob/master/user_interface/ScreenBase.gd)   
Abstract base class for all UI screens. Individual screens extend this class to implement specific functionality.
* [GameScreenBase script](https://github.com/Woprok/BossTail/blob/master/user_interface/GameScreenBase.gd)   
Common parent for in-game screens, to ensure that we correctly handle hiding mouse, when game is running.
* [PausableScreenBase script](https://github.com/Woprok/BossTail/blob/master/user_interface/PauseableScreenBase.gd)   
Common parent for pausable screens, to ensure that we correctly handle showing mouse, when game is paused.
* [UI Types](https://github.com/Woprok/BossTail/blob/master/user_interface/UITypes.gd)
Switching screens is defined using `enum Mode`

## Core Assets and Data:
* [UIMenuTheme resource](https://github.com/Woprok/BossTail/blob/master/user_interface/assets/UIMainTheme.tres)
Defines primary theme for all UI. Most custom controls has also separate theme resources.
* [Input Prompts](https://github.com/Woprok/BossTail/tree/master/user_interface/input_prompts)  
Input prompts are using font for displaying the glyphs in RichTextLabel control. Each glyph is defined as symbol in font. Input Prompts scripts handle conversion from godot Key enum to symbol. This is used in [TutorialHint](https://github.com/Woprok/BossTail/blob/master/user_interface/controls/Tutorials/TutorialHint.gd) to set text by converting Prompt to Key to Symbol. Thus replacing tutorial actions as defined in [TutorialDataModel](https://github.com/Woprok/BossTail/blob/master/data_resources/TutorialDataModel.gd) with Symbols.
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