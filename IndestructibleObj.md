`src/server/objects/gameObject.ts`

The base class for all server-side game objects to extend off from

 - Game Objects contain:
     - `id: string` The unique id for the object.
     - `xPos: number` The objects position on the x-axis
     - `yPos: number` The objects position on the y-axis
     - `teamNumber: number` The number that identifies which team the object belongs to, preferably using the TEAM constants.
