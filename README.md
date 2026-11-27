# Fortress Fight

A 2D Angry Birds-style physics game in C++, built on my school's custom engine. Launch a projectile, break the blocks, and clear the level.

## What I built

- **Collision detection** between projectiles and blocks
- **Block health system:** a projectile breaks a block once its health reaches 0
- **Ability-selection UI** for switching between 5 abilities, with the selected one highlighted
- **JSON-based level editor:** maps load from data files without recompiling

## Result

- 10+ levels created with the level editor
- Level changes visible in seconds, with no recompiling

## Tech

- Language: C++ 
- Engine: School's custom engine (DigiPen / Singapore Institute of Technology)
- Level data: JSON
- Team: Team of 5
- Duration: 14 weeks

## How to run

1. Clone the repository.
2. Open `BasementDwellers_FortressFight\Product`
3. Run the .exe file

Levels live in `BasementDwellers_FortressFight\Product\Assets\DataMap`. Edit a `.json` file and restart the level to see changes.

## Case study

**Problem.** Every time I moved a block, I had to recompile the game to see the result. That made level design slow.

**Constraint.** The game had to run on the school's custom engine, so I could not use an off-the-shelf level tool.

**What I tested.** Built levels with the editor and checked that every block is loaded in the right place.

**What failed.** A projectile passing through a block, or a first level format that was hard to edit.

**What I changed.** I moved level data out of code and into JSON, and wrote a loader in the engine to read it.

**What happened.** I created 10+ levels and could see each change in seconds without recompiling.

## What I would do next

- An in-game editor with drag-and-drop instead of editing JSON by hand

## Credits

Built at DigiPen Institute of Technology / Singapore Institute of Technology on the school's custom engine. [Credit teammates, artists, or asset sources here.]
