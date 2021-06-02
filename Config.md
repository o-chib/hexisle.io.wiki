config.ts
* Config sets the configurations for Phaser3.
* It sets different settings for game, like width and height of the game window.
* Sets the scale of the canvas object within the webpage to `Phaser.Scale.Envelop`, which makes the game window (or camera) resistant to zoom ins/out and consistent across screens.
* Boot scene is the first scene specified in the list, and hence is the first scene Phaser3 starts and renders on screen.
* "scene" attribute in config loads scene into the game but doesn't start them.
* "dom" attribute is set to "createContainer: true" so we can parse HTML form in Phaser3.