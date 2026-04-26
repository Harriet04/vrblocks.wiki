# Simple Coding Mode
This accessibility feature allows users to code with blocks from one centralized space as opposed to walking around and bending to pick up blocks. 

# How it works
The program features a button on the level table that, when pressed, swaps between coding modes in `CodingModeSettings`. `CodingModeSettings` sets all the settings values for coding modes as well as handles all necessary actions on mode swaps. When swapped, all current blocks besides the `StartQueue` block disappear and prefabs are resized to their new values. Depending on the mode, blocks have physics turned on and off.

Block prefabs all have `AddObject`, within which has the code to read what the current settings are and spawn in blocks accordingly.

## Standard Mode
In standard coding mode, blocks have gravity, physics, and are large. User needs to pick them up and manually attach them to each other to work.

## Simple Mode
In simple coding mode, blocks do not have gravity and are resized to be small and spawn at fixed positions in a corresponding window that appears. Blocks spawn in stacks of 8 before moving to a new stack for space purposes, they are still connected.

**--> Simple Mode does not currently support the use of function blocks <--**