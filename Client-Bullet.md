clientBullet.ts
* It holds the bullet sprite.
* On create, its sprite texture is initialized to the red/blue version using team number.
* Additionally, on create - the scene that it is part of will play a bullet shoot sound (if the game isn't muted).
* The update function sets the sprite position to the position of the object literal.