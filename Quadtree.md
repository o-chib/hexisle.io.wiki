file: quadtree.ts

 - An 8-depth 4-way tree that’s split into four even quadrants as the depth increases.
 - Collision objects are placed into the quadtree nodes, each collision object containing the rectangular box bounds and a reference to the object it is holding (the player, bullet, etc.).
 - Quadtree nodes have bounding boxes and a list of collision objects that are placed in them.
 - Inserting into a quadtree:
     - Go as far down into the tree as possible where the object does not hit any quadtree-node splitting bounds, and play the quadtree into the lowest node’s collision object list.
 - Deleting from the quadtree:
     - Find the location of the collision object in the same way as inserting, once getting to the list of collision objects, match an id of the object to the input object and delete it from that node’s collision object list.
 - Updating from the quadtree:
     - Delete the old collision object and insert a new collision object at the updated location.
 - Searching the quadtree:
     - Given a box to search in, finding every quadtree node that intersects it, and placing all the collision objects of those nodes into a list.
