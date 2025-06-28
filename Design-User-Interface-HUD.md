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
![image](https://github.com/user-attachments/assets/19d282eb-5333-4eed-aa7c-36f73f872e9f)  
- Displays the boss's current health
- Animated when taking damage for visual feedback

### Player Health Bar
![image](https://github.com/user-attachments/assets/888f62f5-ed85-477b-8537-d66c18eb971e)  
- Displays the player’s current health
- Animates when taking damage for visual feedback

### Player Action Bar
![image](https://github.com/user-attachments/assets/44501801-727d-4649-a03e-2b07afccbb4c)  

- Shows all player abilities in order from left to right: 
   - Melee Attack
   - Ranged Attack
   - Dash
   - Jump
- Visual indicators:
   - Green - Ability available
   - Red - Ability on cooldown  
   - Ranged Common Attack - Pebble    
   shows available ammunition 3 dots: Green - available, Red - used  
![image](https://github.com/user-attachments/assets/e137e195-1437-4a33-ba51-e46841362083)  
   - Ranged Special Attack - Fly       
   Replaces pebble UI when the Fly is available  
![image](https://github.com/user-attachments/assets/e38eb3ff-9931-412b-8bba-1ecbc5fea0dc)  
   - Jump works as progress bar, showing the jump height  
![image](https://github.com/user-attachments/assets/30e3e715-2b46-4046-8a65-eda42723359e)  

### Tutorial Hints
![image](https://github.com/user-attachments/assets/989a2603-c3b2-4a91-8638-fce8d88d93c9)  
- Provides instructions during tutorial levels:
   - Tip Goal - Current objective 
   - Tip Flavor - Optional narrative/supporting context
   - Tip Title - Short label that described Tutorial step
   - Tip Description - Main content, can include input prompts 
- Input prompts are updated based on user keybinds
