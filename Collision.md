collision.ts

 - All collisions are based on a [collision grid](https://github.com/o-chib/teamIO-project/wiki/Collision-Grid) structure.
 - Although collisions in the collision grid are rectangle-based, game collisions are circular based.
 - Various collisions checks done per game update:
     - Campfire - Player Collisions:
         - Each campfire is checked for players colliding with it and capture progress is set accordingly.
     - Bullet Collisions:
         - A bullet is checked for collisions with enemy structures/players.
     - Update Player Position:
         - When a player moves, this checks whether a player collides with any structure. If the player does, it stops the player, if not, it will move the player and also have the player get any resources it collided with in the new position.
     - Object - Player Collision:
         - Checks whether an object collides with any player, returns a boolean. Used to give permission to build a structure in a certain tile.
     - Finding Direction of Closest Enemy:
         - Finds all enemy players in the collision grid in a specific range from a specific object, finds the closest one, the direction of the enemy player, and returns this direction as a radian number. Used for finding a target for a turret.
     - doCirclesCollide:
         - Checks whether two objects (as circles) are colliding. Used as a helper function for collisions and sending only objects within a player’s view distance to their browser.
