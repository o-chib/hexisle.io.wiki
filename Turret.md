turret.ts

 - Extends DestructibleObj, also contains:
     - tile: Tile
     - direction: number (angle in radians)
     - reloadTimer: number (0 means it can shoot)
     - hasTarget: boolean
     - gameShootBullet (callback function for the game to shoot a bullet)
 - Contains methods to:
     - aim and fire bullets if possible
