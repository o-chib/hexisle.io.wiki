hextiles.ts

 - HexTiles contain the backend representation of the game arena, meaning each tile, map generation, chunk/camp generation, and boundary generation.
 - The tile map is represented in offset odd-q coordinates.
     - Coordinates are represented as q and r, for column and row respectively.
     - An extremely helpful resource for hex-coordinates and related calculations:
	https://www.redblobgames.com/grids/hexagons/
 - The tilemap has variable generation, being able to change map size, hex-size, hex radius around camps, etc.
     - when changing the hex size or hex radius around camps, new chunk assets must be made to conform to the new sizes.
     - Often used utility functions
         - cartesianToOffset:
             - Given a cartesian x and y point, returns the associated hex coordinate.
         - offsetToCartesian:
             - Given an offset q and r coordinate, returns the associated cartesian point.
         - getHexRingPoints:
             - Takes in a tile, returns all tiles in a hex-ring at a specified radius around the center tile (similar to a hex-perimeter).\
![](https://user-images.githubusercontent.com/56622841/118221226-0f1f3500-b432-11eb-9f4d-2961b4316d0a.png)
         - getHexRadiusPoints:
             - Takes in a tile, returns all tiles in a hex at a specified radius around the center tile (similar to a hex-area).\
![](https://user-images.githubusercontent.com/56622841/118221238-134b5280-b432-11eb-8749-f4898bba4514.png)
         - checkIfValidHex:
             - Checks if an offset coordinate is on the map (ensures there are no indexing errors with the tilemap).
     - Tilemap Generation
         - Generating the Tilemap:
             - Finds the amount of hexes able to be fit in the map depending on the map size, iterates through every possible point in a rectangle shaped as the map size, and makes a 2D array of Tiles, indexed by their offset (q, r) coordinates. Each tile is defaulted to have OUT_OF_BOUNDS as the build type.
         - Generating the Chunks (camps and the associated territory around them):
             - A chunk is defined as a collection of tiles in the form of a pointy-top hexagon, determined by the getHexRadiusPoints function. We have set the size of the chunk to have a radius of 4 tiles excluding the center tile; i.e, the largest distance between two vertices is (2 * radius + 1)= 9 tiles. 
                 - Reminder, changing these numbers will require an accompanying chunk asset.
             - The center tile of a chunk is set to contain either a CAMP or a BASE building. The rest of the tiles in a chunk are set to have build type NONE. Visually, these tiles can be neutral or be tinted with a team color (which we call territory) - which affect other game mechanics like building.
             - The arena shape is designed to take in a central chunk, and keep adding rings of campfires around it until no more rings can fit the Tiles 2D array.\
![](https://user-images.githubusercontent.com/56622841/118221241-16464300-b432-11eb-9936-bfd19c2fb471.png)
         - Generating the Boundary:
             - Boundaries are generated at the same time as chunks are being created. When a chunk of Radius=4 is generated, an additional ring of Radius=5 from the center tile which is set to have build type BOUNDARY only if the tile it is occupying was previously OUT_OF_BOUNDS.
             - As more tiles are set to build type NONE due to chunk generation, these boundary tiles get overwritten as well. Once all the chunks are created, the final boundary will be an exact outline of the arena extending outwards by one tile. 
             - Note: In case of irregular map dimensions, additional checks are in place to make sure that a chunk won’t be added as a playable chunk, if its boundary ring cannot be validly placed in the map (Out-Of-Array-Bounds mainly).
             - These boundary tiles are additionally pushed into another structure boundaryCoords so that colliders can be attached to prevent players from leaving the arena.\
![](https://user-images.githubusercontent.com/56622841/118221251-18a89d00-b432-11eb-94b1-6ba3983f72df.png)
         - Generating Bases:
             - As the resulting arena shape takes the form of a flat-top-hexagon, the width is larger and is used as a guideline to determine the maximum number of camps that can fit horizontally, which we can infer map radius in terms of chunks. Done by getNumCampfiresInMapRadius().
                 - Note: Boundary tiles are also taken into consideration during calculation.
             - Once Radius-in-Chunks(AKA campfiresInHalfWidth in code) is found, bases are placed at chunk centers that are around 75% of the radius from the center in any of the six traversable directions for chunks.
             - Bases are placed at complementary positions depending on the number of teams. For two teams, the bases mirror each other. The direction they mirror by is randomized each match.
     - Notable functions used for Arena Shape Generation
         - getAdjacentCampfirePoint:
             - Given the offset q and r coordinates of a chunk center, returns the offset coordinates of a chunk center that shares an edge. Six possible directions - NE, E, SE, SW,W, NW.
         - traverseCampfires:
             - Given an offset q and r coordinate  of a chunk center and distance ‘d’ to travel, returns the offset coordinate of the chunk center located ‘d’ chunks away from the given chunk. Six possible directions - NE, E, SE, SW,W, NW.
         - getCampfireRingPoints:
             - Takes in the offset q and r coordinates of a chunk center, returns all chunk center offset coordinates in a hex-ring at a specified radius around the center chunk (similar to a hex-perimeter).\
![](https://user-images.githubusercontent.com/56622841/118221261-1f371480-b432-11eb-8835-d0f3800dba4d.png)
         - getCampfireRadiusPoints:
             - Takes in the offset q and r coordinates of a chunk center, returns all chunk center offset coordinates in a hex at a specified radius around the center chunk (similar to a hex-area).\
![](https://user-images.githubusercontent.com/56622841/118221256-1ba38d80-b432-11eb-9336-853269032eb0.png)
     - Tiles
         - Contain:
             - offset_coord: OffsetPoint
             - cartesian_coord: Point
             - teamNumber: number
             - building: string
             - buildingObj: any (this is a reference to an actual building)
         - Contains methods to:
             - check for, set, and remove buildings
             - change team
             - check if in the playable game area
         - Tile Building Types:
             - OUT_OF_BOUNDS:
                 - Out of the game map, but exists in the tilemap.
             - NONE:
                 - Empty tile in the playable area, may or may not be a part of a team’s territory.
             - CANT_BUILD:
                 - The tile is unable to be built on. Used so players cannot build on the outer edges of bases (bases are big and on more than one tile).
             - BOUNDARY:
                 - The tile is a map boundary tile, meaning the player collides with it.
             - WALL:
                 - The tile contains a wall.
             - TURRET:
                 - The tile contains a turret.
             - CAMP:
                 - The tile contains a camp.
             - BASE:
                 - The tile contains the center of a base.
