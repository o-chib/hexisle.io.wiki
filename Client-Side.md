This side of the code will be bundled up using [Webpack](https://webpack.js.org/) and then placed as `game.js` within the `public` folder. This is what will be sent to all players connecting to the game.

The client side also utilizes the [Phaser 3.52](https://phaser.io/) framework for scene management, navigation, rendering, and an assortment of other task. The client side does not use Phaser for game logic as that should be handled on the server side.

You can compile the code using `npm run build` to build with Webpack's `development` mode and `npm run build-prod` to build using `production` mode.