## Debug Configuration
The project includes a simple debug mode toggle found in the `GameInstance` script:  
`@export var enable_debug: bool = true`  

When `enable_debug` is set to `true`, the following debug features become available:
- Additional levels are visible in the level selection screen
- Debug hotkeys are enabled

### Adding New Debug Functionality
Ensure that all new debug features are enabled/disabled by `enable_debug`  
  
If you implement additional debug features, document them briefly here to keep this section up to date.  

### How to Add New Levels for Debug / Testing
To add a new level (for debug or otherwise):
1. Open `GameInstance.gd`
2. Add a new entry to the `GameLevels` enum:   
`enum GameLevels { ..., YOUR_LEVEL_NAME }`
3. Add a corresponding entry to the `Levels` dictionary:   
`Levels[GameLevels.YOUR_LEVEL_NAME] = "res://scenes/levels/your_level.tscn"`
4. Open `LevelScreen.tscn`
5. Add a new button for selecting the level and add callback that calls:  
`GameInstance.TravelToLevel(GameInstance.GameLevels.YOUR_LEVEL_NAME)`