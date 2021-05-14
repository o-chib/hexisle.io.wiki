mapResources.ts

- Contains the system for resources that spawn on the map that players can pick up.
- Starts off spawning an initial amount of resources, followed by a random amount at a set interval until it hits a maximum resource count.
    - Note: the number of resources added is capped to a set number (i.e. generate a maximum of 5 per update cycle).
- Resources are spawned on the map in completely random coordinates, the only restrictions are:
    - cannot spawn on buildings/campfires
    - cannot spawn on captured territory
- contains methods to:
    - add initial resources
    - update map resources if possible (checks if it's been enough time since the last update and that there are not the max amount of resources allowed)
    - generate a resource (with random type corresponding to a different drop rate)
    - delete a resource
