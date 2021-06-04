collisionGrid.ts

 - A static square grid of configurable size(in constants) that holds objects within each square/box and all that overlap any dividing lines.
 - Collision objects are placed into the grid boxes, each collision object containing the rectangular box bounds and a reference to the object it is holding (the player, bullet, etc.).
 - Collision objects are taken from a collision object pool to reduce garbage collection.
 - Grid boxes have only a list of collision objects that are placed in them, and are set to null if nothing is in them.
 - Inserting into a grid box:
     - The object's position is calculated from division to find the indice(s) of the box(es) that it collides with. If it is wholly contained in a box, it is place in it. If not, it's placed in a top level array that contains all objects that intersect grid boxes.
 - Deleting from the grid box:
     - Find the location of the collision object in the same way as inserting, once getting to the list of collision objects, match an id of the object to the input object and delete it from that node’s collision object list. If the box has no elements left in it, set it to null to minimize memory usage and maximize cache hits.
 - Searching the grid box:
     - Given a 4 locations representing a box to search in, finding every grid box that intersects it using division to find indices of the corners of the search box. Find all objects those boxes and if the search box intersects grid boxes, place all collision objects of the top level array into a list.
