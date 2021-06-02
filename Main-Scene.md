mainScene.ts
* Called from the Main Menu Scene when the Play button is pressed.
* Handles client side gameplay input as well as visual representation of game logic.
* Initializes all client side objects, camera, sounds and key/event listeners.
* Launches the Help Overlay Scene and the HUD Scene in parallel to Main Scene.
* Contains the main game update loop that handles logic like drawing sprites with correct position and orientation within the viewport (or camera), taking input from the player through keyboard presses or mouse input and doing actions based off it.
* Sends input based events/messages to server side, and receives responses each update from server which gets updated visually on-screen.
* Additionally emits events to the parallel UI scenes (Ex: updating health bar or showing the help popup).