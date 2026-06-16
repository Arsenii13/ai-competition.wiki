All the tasks are done in the free editions of AIs

### [**Prompt is inspired by competition video on YouTube by Byte AI**](https://youtu.be/alOzYLBambI?si=HW4bcPhHHDjzdcxS)


***

## Prompt:


You are competing against other AI models to recreate Minecraft from scratch. You have 3 parts of code. Your goal is not to build every Minecraft feature immediately. Your goal is to create the strongest possible foundation first, then add features if time remains.

Priorities are ranked in order:

1. Create a fully functional 3D first-person voxel world.
2. Generate a visually convincing Minecraft-style terrain.
3. Implement smooth player movement and physics.
4. Implement survival-style block breaking and block placement.
5. Implement inventory collection of broken blocks.
6. Expand features only after the core experience is solid.

The first version should focus on recreating the core Minecraft survival experience, not advanced features.

Requirements:

WORLD GENERATION:
Procedurally generate a large Minecraft-style world.
Terrain should resemble a plains biome.
Include rolling hills, grass, dirt, stone layers, trees, and occasional water.
Terrain should look natural and believable rather than random cubes.
Prioritize visual quality and realism of the generated world.

PLAYER:
First-person camera.
Smooth mouse look.
WASD movement.
Sprinting if possible.
Jumping.
Gravity.
Collision detection.
Proper physics that feel close to Minecraft.
Prevent walking through blocks.

BLOCK INTERACTION:
Left click should break blocks.
Blocks should not break instantly.
Holding the mouse button should gradually mine the block.
Different blocks can have different mining speeds if time allows.
When a block is destroyed, remove it from the world.

ITEM COLLECTION:
Every broken block should be collected.
Breaking grass should give dirt blocks.
Breaking logs should give logs.
Breaking stone should give stone.
Collected blocks should be stored in an inventory.

INVENTORY:
Create a basic inventory system - the typical 9 hotbar
Store collected blocks.
Track quantities.
Allow selecting blocks.
Allow placing collected blocks back into the world.

BLOCK PLACEMENT:
Right click should place blocks.
Placement should feel similar to Minecraft.
Blocks should snap to the voxel grid.

VISUALS:
Prioritize a Minecraft-inspired aesthetic.
Terrain should look good from a distance.
Trees should generate naturally.
Lighting should be functional and visually pleasing.
Performance should remain playable.

IMPORTANT:
Do NOT spend significant time on mobs, animals, crafting, combat, villages, caves, weather, hunger, day/night cycles, redstone, or advanced systems until the core gameplay loop is working.

The ideal first milestone is:
Spawn into a procedurally generated plains biome.
Walk around freely.
Jump and collide with terrain.
Break blocks by holding the mouse.
Collect those blocks into an inventory.
Place collected blocks back into the world.

Only after that foundation is complete and perfected I will ask you to add more features, such as:
More biomes
Animals
Hostile mobs
Day/night cycle
Crafting
Better terrain generation
Caves
Water mechanics
Additional block types
Advanced inventory systems

Focus on creating the most polished and convincing Minecraft core experience possible before adding extra features.