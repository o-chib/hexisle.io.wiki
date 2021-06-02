ProgressBar.ts
* This is not a scene, but is used by the HUD scene to draw custom health/information bars with an icon and bar assets.
* Various parts of the bar are wrapped in [Phaser.GameObjects.Containers](https://photonstorm.github.io/phaser3-docs/Phaser.GameObjects.Container.html).
* This allows easy scaling (overall or specifically the length of the bar), relative positioning, flipping, etc., of these bars.
* Contains update functions to overwrite text information on the bar or the scaling of the health bar based on percentage.