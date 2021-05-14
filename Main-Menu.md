mainMenu.ts
* MainMenu scene is called from Preloader scene.
* The job of MainMenu to act as a landing page for users to put their username, choose a game lobby, change options or check the health menu.
* MainMenu imports a HTML form from "supportfiles/form.html" from the public folder. This form takes input for username and sets a list to display active game lobby.
* MainMenu on load asks the server to send a list of active game lobby, and it then populates a list in "form.html" to display active games.
* MainMenu also sends a JOIN_GAME message to the backend, to see if the client was able to join a game or not and only then it sends the client to the actual game.
* MainMenu scene starts MainScene which is the main game scene.