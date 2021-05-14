collision.ts

 - All collisions are based on a [quadtree](https://github.com/o-chib/teamIO-project/wiki/Quadtree) structure.
 - Although collisions in the quadtree are rectangle-based, game collisions are circular based.
 - Various collisions checks done per game update:
     - Campfire - Player Collisions:
 - Each campfire is checked for players colliding with it and capture progress is set accordingly.
     - Player - Bullet, Player - Resource Collisions:
         - Each player is checked for collisions with it, enemy bullet collisions reduce hp, resource collisions remove the resource from the map and give the player the corresponding resource amount.
     - Building - Bullet Collision:
         - Each building is checked against enemy bullets, which reduces building hp.
     - Object - Structure Collision:
         - Checks whether a player collides with any solid wall/structure, returns a boolean. Used to give permission to the player to move to a certain position.
     - Object - Player Collision:
         - Checks whether an object collides with any player, returns a boolean. Used to give permission to build a structure in a certain tile.
     - Finding Direction of Closest Enemy:
         - Finds all enemy players in the quadtree in a specific range from a specific object, finds the closest one, the direction of the enemy player, and returns this direction as a radian number. Used for finding a target for a turret.
     - doCirclesCollide:
         - Checks whether two objects (as circles) are colliding. Used as a helper function for collisions and sending only objects within a player’s view distance to their browser.
