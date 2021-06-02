clientCampfire.ts
* It holds the campfire sprite, its associated territory sprite and a hexagonal progress ring sprite.
* Campfire sprite is initialized to unlit texture. Territory sprite is initialized to neutral texture. Progress ring is initialized to first frame that is empty.
* The update function gets the capture progress and team number from the object literal and uses it to handle visual animations of the campfire and ring sprites, as well as the texture of the territory.
* The ring animation progress is set to the campfire's capture progress.
* Campfire Lit animation is played by the campfire sprite if the team number is not set to `Constant.TEAM.NONE`, otherwise it remains as Campfire Unlit sprite.
* Territory sprite texture is set to red/blue/green versions based on team number.