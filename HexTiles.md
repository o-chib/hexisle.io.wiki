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

