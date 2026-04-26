# Sandbox Mode
This feature allows the user to create their own levels using the program's level editor.

## How it works
The `SandboxMode` begins with a coordinate plane grid system placed in the center table of the room. Each grid cell is able to have a GameObject placed inside in order to build the level.

Within the sandbox mode is a `PlacementSystem` that contains the prefabs for every object able to be placed inside the grid. Users can cycle through prefabs through controller input and see which prefab is selected via the highlighted outline in the targeted grid cell. These prefabs are stored in a list for cycling. 

Once placed, the placed GameObject is added to a vector list of `GridObjects`, containing the prefab and its coordinated in the grid. Placed objects can also be deleted and removed from the placement list.

**--> Levels can not be run unless both a flag and turtle exist <--**

## Saving Levels
Levels can be saved via the menu on the wall. Users have the ability to name each level before saving them to their computer and can load levels from their computer as well. 