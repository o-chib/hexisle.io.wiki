mainMenu.ts
* Called from Preloader scene.
* Menu for users to put their username, choose a game to join (or let the server auto-select one for you), change options, or check the help menu.
* MainMenu imports a HTML form from "supportfiles/form.html" from the public folder. This form takes input for username and sets a list to display active game lobby.
* On load, asks the server to send a list of active games then populates the list in "form.html" to display the games in a drop-down menu.
* When the player hits 'Play', sends a `JOIN_GAME` message to the back-end, to see if the client was able to join a game or not and only then it sends the client to the actual game. If it cannot join the game it will display the server's error message.
* After successfully joining a game, MainMenu scene starts MainScene to start the actual game.