player.ts

 - Extends DestructibleObj, also contains:
     - socket: SocketIOClient.Socket
     - name: string
     - resources: number
     - xVel: number
     - yVel: number
     - direction: number (angle in radians)
     - lastUpdateTime: number
 - Contains methods to:
     - update resource counts
     - update direction
     - update velocity
     - remove all velocity
     - update position (inside is a check for collisions with any solid objects)
     - checking if can afford, buying, and refunding structures
     - respawning the player
