Welcome to the vrblocks wiki! (Group 1)

[--> [Group 2's Page] <--](https://github.com/Hariet04/vrblocks/wiki/Home-(Group2))

This wiki is an aid for additional contributors to understand how the current codebase is organized.

**[PLEASE NOTE: this wiki is not finished and some links may lead to empty pages]**

Admittedly, we have not been faithful adherents of the tenets of Object Oriented Programming, and there is a lot of cross cutting between objects, a lot of public variables, and little respect for object hierarchies.

Nothing some good ol' documentation can't fix!
# Overview
This project has the following major parts.

* The UI
  * [PlayerUIManager](https://github.com/Harriet04/vrblocks/wiki/PlayerUIManager)
  * [LevelUIManager](https://github.com/Harriet04/vrblocks/wiki/LevelUIManager)
  * [HandBoundUIHandler](https://github.com/Harriet04/vrblocks/wiki/HandBoundUIHandler)
  * [GameStartMenuManager](https://github.com/Harriet04/vrblocks/wiki/GameStartMenuManager)
* The execution logic
  * [ExecutionDirector](https://github.com/Harriet04/vrblocks/wiki/ExecutionDirector)
  * [TurtleMovement](https://github.com/Harriet04/vrblocks/wiki/TurtleMovement)
  * [TurtleCommand](https://github.com/Harriet04/vrblocks/wiki/TurtleCommand)
* The interaction
  * [ControllerModels](https://github.com/Harriet04/vrblocks/wiki/ControllerModels)
  * [SnapTurnDynamicReassignment](https://github.com/Harriet04/vrblocks/wiki/SnapTurnDynamicReassignment)
  * [ControlTutorialHandler](https://github.com/Harriet04/vrblocks/wiki/ControlTutorialHandler)
  * [BlockGrabInteractable](https://github.com/Harriet04/vrblocks/wiki/BlockGrabInteractable)
  * [ControlSchemeIndicator](https://github.com/Harriet04/vrblocks/wiki/ControlSchemeIndicator)
* The block snapping mechanism
  * [BlockSnapping](https://github.com/Harriet04/vrblocks/wiki/BlockSnapping)
  * [CollisionForwarding](https://github.com/Harriet04/vrblocks/wiki/CollisionForwarding)
  * [SnappedForwarding](https://github.com/Harriet04/vrblocks/wiki/SnappedForwarding)

Not included here are Components provided by the Unity XR Interaction Toolkit, like LocomotionSystem, as complete documentation already exists for these Components on the Unity website.
# Level Design
We have created a Google Doc to define each level's key elements, including a sketch of the level, the level's objective(s), star rating requirements, unlocks upon completion, and other notes. The document can be viewed [here](https://docs.google.com/document/d/1asW-aQzCYENZriPZfZXiuVGHHNoUHwOSYthGAnmwEsk/edit?tab=t.0).

We have also created a dedicated Figma project for sketching out the level layouts using an isometric block-based style, including reusable assets for easier level creation. This project can be viewed [here](https://www.figma.com/design/Kk4WylaqCZOelx06ohDo7q/VR-Blocks-Level-Design-Sketches?node-id=2156-1881&p=f&t=G4WLzqe7nQaKixhH-0).


