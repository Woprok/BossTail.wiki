## UI

UI is using Screen based solution. We have single UIManager that handles


## Classes:
* UIManager
Manages UI Screens and transition between them.
* ScreenBase
Core screen class, no direct functionality. 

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
HUDScreen is collection of various widgets/controls: HealthBars, TutorialHints, Actions
HealthBars is extended progress bar to simplify workflow for displaying health of player and boss,
TutorialHints
* PausaScreenBase - PauseScreen, VictoryScreen, DefeatScreen   
Screens that are use-able, when game is paused.