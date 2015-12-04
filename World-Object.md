# Oimo.js World
The world is where all the action happens... literally. You can set gravity, object scale, and much more.
## Construction
`new OIMO.World(timeStep, broadphase, iterations, useStats);`  
Creates a new world with the specified parameters.

<b>Parameters:</b>
- `timeStep` is a number of seconds between each step (represented with `1 / n`, where `n` is the recommended fps);
- `broadphase` is the ID of the broadphase used to detect collisions (`1` for brute force, or n^2 detection, `2` for sweep and prune and `3` for dynamic bounding volume tree);
- `iterations` is a number that specifies the amount of iterations the constraint solver uses: less for more speed and more for more accuracy;
- `useStats` is a boolean indicating whether or not to use stats.