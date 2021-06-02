HUDScene.ts
* Is called parallel to Main Scene.
* Listens for events from the main scene and updates itself accordingly.
* Creates `ProgressBars` to represent health bars for the player, the red team base and the blue team base; as well as to represent the player resource inventory and the in-game timer.
* Also contains the sound toggle button and the quit game button.
* Anchors all these UI objects to different locations on the viewport/screen.
* Every update, the various health bars, resource counter and game timer is updated with new information.
* Clicking on the sound toggle button will mute all sounds (Background and SFX).
* Clicking on the quit button will force your player out of the current game and return to the main menu.