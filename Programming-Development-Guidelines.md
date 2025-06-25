We aim to follow the official [Godot GDScript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html) as a baseline for consistent, clean, and maintainable code.  

In addition to the official guide, please adhere to the following team-specific practices:   

### 1. Typing & Code Clarity     
Use explicit typing wherever possible (var health: int = 100 instead of var health = 100). Explicit types make the code easier to read, refactor, and debug.     

Avoid dynamic typing unless absolutely necessary. 

Write clear, descriptive variable, method, and class names that follow the chosen naming convention.  

If lost, try to at least match the style in edited scripts.  

### 2. Expose Parameters   
Expose parameters in the inspector using @export or export so designers can tweak values without modifying the code.  

Whenever possible, make behaviors configurable through exported variables rather than hardcoding values.  

### 3. Branching & Version Control
Keep the master branch always functional and stable.

Do not commit broken or experimental code to master. Create feature branch and merge it once it's stable.  

### 4. General Practices
Keep code modular - favor reusable components and scripts. Avoid duplicating large chunks of the code.

Write comments when logic is complex or non-obvious, but avoid redundant comments.

Follow consistent code formatting (indentation, braces, spacing) as defined in the style guide.

Test your changes locally before committing.