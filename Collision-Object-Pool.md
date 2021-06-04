collisionObjectPool.ts

- This is an object pool just for collisionObjects that are used in the [collision grid](https://github.com/o-chib/teamIO-project/wiki/Collision-Grid).
- This pool is initialized to a set value, and only stores an array of ready to use collisionObjects.
- When a new object is requested and there are no free collisionObjects, the pool creates a percent more of the current size of the pool.