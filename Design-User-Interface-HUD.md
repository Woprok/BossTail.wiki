# In-Game UI
The in-game UI (HUD) provides essential feedback to the player without overwhelming or distracting them. It is designed to stay out of the way during intense moments while still conveying critical information.  

### Goals
- Minimalistic and unobtrusive
- Display only essential information
- Avoid drawing attention away from the boss or environment

## Screens

### Common HUD
![image](https://github.com/user-attachments/assets/cb2bbd64-381b-41ef-86a3-95a8d4b06f16)
- The standard HUD includes only the core UI elements:
   - Boss Health Bar
   - Player Health Bar
   - Player Action Bar   
  
### Tutorial HUD  
![image](https://github.com/user-attachments/assets/56a1ade1-5c3f-40d7-9edc-ade802b8875c)
- Extends the Common HUD with an additional Tutorial Hint Panel, designed to guide new players through mechanics and controls.
  
### None
![image](https://github.com/user-attachments/assets/ab7563fc-c9f7-487e-9a7b-75afd2a102e3)
- Used during cutscenes or narrative moments.
- Does not contain any UI elements to allow full visual focus.

## UI Elements

### Boss Health Bar
![image](https://github.com/user-attachments/assets/44501801-727d-4649-a03e-2b07afccbb4c)  
- Shows boss current HP
- Animated on damage taken
### Player Health Bar
![image](https://github.com/user-attachments/assets/19d282eb-5333-4eed-aa7c-36f73f872e9f)  
- Shows player current HP
- Animated on damage taken
### Player Action Bar
![image](https://github.com/user-attachments/assets/888f62f5-ed85-477b-8537-d66c18eb971e)  
- Shows all player actions: Melee Attack, Ranged Attack, Dash, Jump
- Visual indicators:
   - Green - available
   - Red - cooldown
- Jump works as progress bar, showing the jump height
### Tutorial Hints
![image](https://github.com/user-attachments/assets/989a2603-c3b2-4a91-8638-fce8d88d93c9)  
- Shows current tutorial data
   - Tip Goal  
   - Tip Flavor
   - Tip Title
   - Tip Description
- Tip Description supports Input Prompts, showing current keybinds 
